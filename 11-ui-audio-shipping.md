# 11. 画面、音、配布

## 11.1 画面（UI）

- 文字は等倍のカメラで描く。3Dと一緒に小さく描くと、読めなくなる。
- 日本語の書体を同梱する。既定の書体には日本語がなく、四角になる。
- 字の大きさは、画面の高さに合わせる。4Kと1080pの両方で見る。
- **「いま何をすればいいか」を、いつも1行で出す。** 作業の一覧は、できるものと、待っているもの（理由つき）を分ける。
- 札や案内が重なる不具合を、何度も直した。置く場所を決めるとき、ほかの札と、画面の固定の枠を、両方避ける。
- 操作の説明は、その操作ができるときにだけ出す。
- 「できました」と出す前に、本当にできたかを確かめる。自分が乗っている重機は戻らないのに「戻しました」と出ていた。
- ゲームパッド、キーの変更、色の見分けにくさ、字の大きさは、後から足すと大変。【一般。このゲームでは一部だけ】

## 11.2 操作の気持ちよさ

- 1人称の道具は、動き出しに少しだけ重さを付ける。入力から画面の変化までは、できるだけ短く。
- 当たったとき、音、粉、小さな揺れを**同じコマ**に出す。
- 作業の終わりを、はっきり見せる（貫通で光が差す、壁が崩れる）。
- 工程を増やすときは、「選べる順番」「途中の見た目の変化」「1回の短さ」をそろえる。どれかがないと、ただの手間になる。
- 前と後の写真を並べて見せる。同じ場所、同じ時刻の光で撮る。やった仕事が、自分の目で分かる。

これらの合否は、数値でも自動でも決まらない。人が触って決める。

## 11.3 音

録音を1つも使わず、全部を計算で作った。規約の心配がなく、回転数や負荷に合わせて連続に変わる。その代わり、**生き物の声や人の声には向かない**。

```rust
use bevy::{
    audio::{AddAudioSource, ChannelCount, Decodable, SampleRate, Source, Volume},
    prelude::*,
};
use std::{
    sync::{Arc, atomic::{AtomicU32, Ordering::Relaxed}},
    time::Duration,
};

/// ゲームと音のスレッドをつなぐ「つまみ」。鍵（Mutex）を使わないので、音が途切れない
#[derive(Asset, TypePath, Resource, Clone)]
pub struct Engine(Arc<AtomicU32>);
impl Engine {
    pub fn set(&self, rpm: f32) {
        self.0.store(rpm.to_bits(), Relaxed);
    }
}

pub struct Synth {
    knob: Arc<AtomicU32>,
    rpm: f32,
    phase: f32,
}
impl Iterator for Synth {
    type Item = f32;
    fn next(&mut self) -> Option<f32> {
        // つまみの急な変化で「プツッ」と鳴らないよう、少しずつ近づける。ここではメモリを確保しない
        self.rpm += (f32::from_bits(self.knob.load(Relaxed)) - self.rpm) * 0.0005;
        self.phase = (self.phase + self.rpm / 30.0 / 44_100.0).fract();
        let x = self.phase * std::f32::consts::TAU;
        Some((x.sin() * 0.5 + (x * 2.0).sin() * 0.25 + (x * 3.0).sin() * 0.12) * (self.rpm / 2000.0).min(1.0) * 0.3)
    }
}
impl Source for Synth {
    fn current_span_len(&self) -> Option<usize> {
        None
    }
    fn channels(&self) -> ChannelCount {
        ChannelCount::new(1).expect("1")
    }
    fn sample_rate(&self) -> SampleRate {
        SampleRate::new(44_100).expect("44100")
    }
    fn total_duration(&self) -> Option<Duration> {
        None
    }
}
impl Decodable for Engine {
    type Decoder = Synth;
    fn decoder(&self) -> Synth {
        Synth { knob: self.0.clone(), rpm: 0.0, phase: 0.0 }
    }
}

pub struct EnginePlugin;
impl Plugin for EnginePlugin {
    fn build(&self, app: &mut App) {
        let e = Engine(Arc::new(AtomicU32::new(0)));
        app.add_audio_source::<Engine>().insert_resource(e).add_systems(Startup, |mut c: Commands, e: Res<Engine>, mut a: ResMut<Assets<Engine>>| {
            c.spawn((AudioPlayer(a.add(e.clone())), PlaybackSettings { volume: Volume::Linear(0.8), ..PlaybackSettings::LOOP }));
        });
    }
}
```

音のスレッドの決まり：

1. **メモリを確保しない、鍵（Mutex）を待たない。** 途切れて「プツッ」と鳴る。やり取りは `Atomic` だけ。
2. つまみは、少しずつ近づける。急に変えると、段差が音になる。
3. 「1回鳴らす」は、`bool` でなく回数を増やす。同じコマに2回起きても、消えない。
4. 読み込んだ直後は、回数を今の値に合わせてから始める。忘れると、完了の音が全部鳴る。
5. フィルターは、低い周波数や強い効きで発散することがある。値を範囲に収める。

場所の音：坑内では外の音をこもらせ、響きを足す。水や風は、いちばん近い所からの距離で大きさを決める。

**確かめていないこと**：波形と動作は確かめたが、音の良し悪しは耳で確認していない。

録音を使うゲーム（RPGの曲や声など）は、ふつうに `AudioPlayer` と `PlaybackSettings` でよい。曲の切り替えは、2つを同時に鳴らして入れ替える。【一般】

## 11.4 配布

**`target/release/game.exe` だけを渡しても、ほかのPCでは動かない。** 実際に渡して、起動しなかった。理由は2つ。

1. 素材のフォルダがない
2. Visual C++ ランタイムがない

```python
# 配布用の組み立て（tools/pack.py の要点）
flags = [
    "-Ctarget-feature=+crt-static",     # ランタイムを exe に含める
    f"--remap-path-prefix={home}=~",    # 開発PCのフォルダ名（人の名前が入っていることが多い）を消す
    f"--remap-path-prefix={root}=.",
]
env = {**os.environ, "CARGO_ENCODED_RUSTFLAGS": "\x1f".join(flags)}
subprocess.run(["cargo", "build", "--profile", "dist", "-p", "game", "--target-dir", "target/pack"], env=env, check=True)
```

まとめる中身：

- exe、`assets/`（変換済みの絵だけ。元の絵は入れない）、必要なDLL
- 使っているライブラリの規約の一覧。`cargo metadata` から自動で作る
- 「はじめに」：展開のしかた、保存の場所、落ちたときに見るファイル

気をつけること：

- 素材は、exe の隣のフォルダから読む。`cargo run` では動くのに、配ると動かない原因の多くはこれ。
- **落ちたときに、黙って消えない。** panic を捕まえて `error.txt` に書き、窓で知らせる。最初の1つだけを出す（後のものは、巻き添え）。
- 配布版のフォルダで試しに遊ぶと、保存ができる。**まとめ直すときに、フォルダごと消さない。** 保存があれば、別の場所で組み立てる。
- まっさらな場所に展開して、起動を確かめる。できれば、別のPC、別の会社のGPUで。このゲームは、開発PCと内蔵Radeonでしか確かめていない。
- 目安の環境を書く。測ったPCより下は「未確認」と書く。

## 11.5 規約

- 素材は、入手した日に、入手元と規約を記録する。
- 公開のリポジトリに入れてはいけないもの：有料の素材、SDK、DLL、もらった写真、鍵。
- 実在の会社の名前、ロゴ、固有のデザインは使わない。
- 迷ったら、止めて人が決める。
