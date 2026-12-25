# 4. 計算の土台：固定刻み、決定論、保存

「あとで協力プレイを足すかもしれない」「記録を再生したい」「速いPCと遅いPCで同じ結果にしたい」のどれかがあるなら、**最初から**この形にする。後からは、ほぼ作り直しになる。
どれもないアクションゲームでも、4.2の固定刻みと補間だけは要る。

## 4.1 4つの決まり

1. 世界を変えるのは「命令」だけ。画面側から直接書き換えない。
2. 結果に関わる計算は整数。`f32` は、同じ式でもCPU、GPU、最適化で最後の桁が変わる。
3. 時計、コマの時間、`HashMap` の順番、スレッドの終わる順を、結果に混ぜない。
4. 乱数は、座標と刻みから作る。

```rust
/// 世界を変える、ただ1つの方法。位置や量は整数に直してから入れる
#[derive(Clone, Copy, Debug, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub enum Act {
    Dig { x: u16, z: u16, amount: u32 },
    Pile { x: u16, z: u16 },
}

#[derive(Clone, Copy, Debug, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
pub struct Order {
    pub tick: u32,
    pub player: u8,
    pub seq: u16,
    pub act: Act,
}

/// 結果に関わるものは全部ここ。HashMap、f32、時計は入れない
#[derive(Clone, PartialEq, Eq, Debug)]
pub struct World {
    pub tick: u32,
    pub size: usize,
    /// 高さ（0.01mm）
    pub height: Vec<u32>,
    /// プレイヤーごとの持っている量（0.01mm）
    pub held: [u32; 4],
}

impl World {
    pub fn new(size: usize, height: u32) -> Self {
        Self { tick: 0, size, height: vec![height; size * size], held: [0; 4] }
    }

    /// 1刻み進める。命令の並びは、届いた順ではなく、決まった順にそろえる
    pub fn step(&mut self, orders: &mut Vec<Order>) {
        orders.sort_by_key(|o| (o.tick, o.player, o.seq));
        for o in orders.drain(..) {
            let held = &mut self.held[o.player as usize % 4];
            match o.act {
                Act::Dig { x, z, amount } => {
                    let h = &mut self.height[z as usize % self.size * self.size + x as usize % self.size];
                    let got = amount.min(*h);
                    *h -= got;
                    *held += got;
                }
                Act::Pile { x, z } => {
                    let h = &mut self.height[z as usize % self.size * self.size + x as usize % self.size];
                    *h += std::mem::take(held);
                }
            }
        }
        self.tick += 1;
    }

    pub fn total(&self) -> u64 {
        self.height.iter().chain(&self.held).map(|v| *v as u64).sum()
    }

    /// 照合値。ずれが起きた刻みを探すのにも使う
    pub fn hash(&self) -> u64 {
        let all = [self.tick].into_iter().chain(self.height.iter().copied()).chain(self.held);
        all.flat_map(u32::to_le_bytes).fold(0xcbf2_9ce4_8422_2325, |h, b| (h ^ b as u64).wrapping_mul(0x100_0000_01B3))
    }
}
```

```rust
/// 座標と刻みから作る乱数。呼ぶ順番に左右されず、どのPCでも同じ値になる
pub fn hash3(x: i32, y: i32, z: i32, seed: u32) -> u32 {
    let mut h = seed ^ 0x9E37_79B9;
    for v in [x as u32, y as u32, z as u32] {
        h ^= v.wrapping_mul(0x85EB_CA6B);
        h = h.rotate_left(13).wrapping_mul(0xC2B2_AE35);
        h ^= h >> 15;
    }
    h = (h ^ (h >> 16)).wrapping_mul(0x27D4_EB2F);
    h ^ (h >> 15)
}
```

### 整数でつまずく所
- **桁あふれ。** 0.01mm単位の高さ同士の掛け算は、32bitをすぐ超える。厚さ200mの土で実際に壊れた。CPUは途中を `i64` に、GPU（WGSLは標準で32bitまで）は上位と下位に分けて掛ける。
- **丸めの余り。** 「掘った量 × ほぐし率」の余りを捨てると、何千回も掘るうちに土が消える。余りを持っておき、次に足す。
- **ずらしの優先順位。** `(a * b) >> 16` を並べると、かっこを忘れて違う値になる。
- 平方根は自作の整数版、角度は表にする。三角関数を結果に使わない。
- 「計算」と「反映」を分ける。全マスの流れる量を先に求め、あとで一度に足し引きする。求めながら書くと、回す順番で結果が変わる。
- 動いているマスだけを計算の対象にする。静かなマスは外す。2.8 → 1.7 → 1.4ms【実測】。照合値は、全部計算したときと完全に同じことを確かめた。

### 総量を守る
土、水、お金、部品のように「湧いたり消えたりしてはいけない物」は、**どこから、どこへ、いくつ**の形でだけ動かす。片方だけ書き換える関数を作らない。
そのうえで、総量を数えるテストを1つ置く。次のような不具合が出たので、作った物は全部この形で確かめるようにした。

- 重機を乗り換えると、バケットの土が消えた（人の番号で持っていた）
- 崩れて積もった土が、天井が抜けたあと「岩」に化けた（総量は合うのに、種類が変わっていた。**種類ごとにも数える**）
- 半分だけ岩のマスに土が積もると、岩まで土と数えた

### 必ず書くテスト

```rust
#[cfg(test)]
mod tests {
    use super::*;

    fn play(speed: impl Fn(u32) -> u32) -> World {
        let mut w = World::new(8, 100_000);
        let mut frame = 0;
        while w.tick < 600 {
            // 描画の速さが違っても、刻みごとの命令は同じ
            for _ in 0..speed(frame).min(600 - w.tick) {
                let r = |k| hash3(w.tick as i32, k, 0, 7);
                let (x, z) = ((r(0) % 8) as u16, (r(1) % 8) as u16);
                let act = if r(2) % 2 == 0 { Act::Dig { x, z, amount: r(3) % 9000 } } else { Act::Pile { x, z } };
                w.step(&mut vec![Order { tick: w.tick, player: (r(4) % 4) as u8, seq: 0, act }]);
            }
            frame += 1;
        }
        w
    }

    #[test]
    fn 総量は変わらない() {
        assert_eq!(play(|_| 1).total(), World::new(8, 100_000).total());
    }

    #[test]
    fn 描画の速さが違っても同じ世界になる() {
        // 60fps、30fps、ばらばら（1コマに0〜3刻み）
        let a = play(|_| 1).hash();
        assert_eq!(a, play(|_| 2).hash());
        assert_eq!(a, play(|f| hash3(f as i32, 0, 0, 1) % 4).hash());
    }

    #[test]
    fn 命令が届いた順では結果が変わらない() {
        let a = Order { tick: 0, player: 0, seq: 0, act: Act::Dig { x: 1, z: 1, amount: 70_000 } };
        let b = Order { tick: 0, player: 1, seq: 0, act: Act::Dig { x: 1, z: 1, amount: 70_000 } };
        let (mut w1, mut w2) = (World::new(8, 100_000), World::new(8, 100_000));
        w1.step(&mut vec![a, b]);
        w2.step(&mut vec![b, a]);
        assert_eq!(w1, w2);
    }
}
```

これに、保存 → 読み込み → 続きが一致、十分待つと静止する、でたらめな命令を渡しても落ちない、を足す。

## 4.2 固定刻みと補間

```rust
use crate::core::{Act, Order, World as Sim};
use bevy::{app::RunFixedMainLoopSystems, prelude::*};

#[derive(Resource)]
pub struct Game {
    pub sim: Sim,
    queue: Vec<Order>,
    seq: u16,
    /// 記録（再現の確かめ、不具合の報告、リプレイに使う）
    pub record: Vec<Order>,
}

impl Game {
    pub fn new(sim: Sim) -> Self {
        Self { sim, queue: vec![], seq: 0, record: vec![] }
    }
    /// 見た目の側は、世界を直接書き換えず、命令を積むだけ
    pub fn push(&mut self, player: u8, act: Act) {
        self.queue.push(Order { tick: self.sim.tick, player, seq: self.seq, act });
        self.seq = self.seq.wrapping_add(1);
    }
}

/// 物理の位置。描画の Transform とは別に持つ
#[derive(Component, Clone, Copy, Default)]
pub struct Body {
    pub now: Vec3,
    pub before: Vec3,
    pub speed: Vec3,
}

/// コマごとに集め、刻みで使う操作
#[derive(Resource, Default)]
pub struct Wish {
    dir: Vec2,
    /// 押した瞬間は、刻みが来るまで覚えておく。刻みの中で just_pressed を見ると、押し逃しや二重が起きる
    jump: bool,
}

pub struct FixedPlugin;
impl Plugin for FixedPlugin {
    fn build(&self, app: &mut App) {
        app.insert_resource(Time::<Fixed>::from_hz(60.0))
            .init_resource::<Wish>()
            .add_systems(RunFixedMainLoop, read_keys.in_set(RunFixedMainLoopSystems::BeforeFixedMainLoop))
            .add_systems(FixedUpdate, (walk, step_sim).chain())
            .add_systems(RunFixedMainLoop, show.in_set(RunFixedMainLoopSystems::AfterFixedMainLoop));
    }
}

fn read_keys(keys: Res<ButtonInput<KeyCode>>, mut wish: ResMut<Wish>) {
    let axis = |a, b| keys.pressed(a) as i32 as f32 - keys.pressed(b) as i32 as f32;
    wish.dir = Vec2::new(axis(KeyCode::KeyD, KeyCode::KeyA), axis(KeyCode::KeyS, KeyCode::KeyW)).normalize_or_zero();
    wish.jump |= keys.just_pressed(KeyCode::Space);
}

fn walk(mut wish: ResMut<Wish>, time: Res<Time>, mut q: Query<&mut Body>) {
    // FixedUpdate の中の Time は、いつも 1/60 秒を返す
    let dt = time.delta_secs();
    let jump = std::mem::take(&mut wish.jump);
    for mut b in &mut q {
        b.before = b.now;
        let ground = b.now.y <= 0.0;
        b.speed.x = wish.dir.x * 4.0;
        b.speed.z = wish.dir.y * 4.0;
        b.speed.y = if ground && jump { 4.5 } else if ground { 0.0 } else { b.speed.y - 9.8 * dt };
        let step = b.speed * dt;
        b.now += step;
        b.now.y = b.now.y.max(0.0);
    }
}

fn step_sim(mut g: ResMut<Game>) {
    let g = &mut *g;
    for o in &mut g.queue {
        o.tick = g.sim.tick;
    }
    g.record.extend(&g.queue);
    g.sim.step(&mut g.queue);
    g.seq = 0;
}

/// 刻みと刻みの間を補う。描画は 144Hz でも、計算は 60Hz のままなめらかに見える
fn show(fixed: Res<Time<Fixed>>, mut q: Query<(&Body, &mut Transform)>) {
    let t = fixed.overstep_fraction();
    for (b, mut at) in &mut q {
        at.translation = b.before.lerp(b.now, t);
    }
}
```

- 物理の位置と、描画の `Transform` を分ける。混ぜると、補間した値が次の計算に入って、ふらつく。
- 遅いPCで1コマに何回も刻むと、さらに遅くなって止まらなくなる。Bevy の `Time<Virtual>` には1コマで進む上限（`max_delta`）がある。上限を超えた分は、ゲームがゆっくりになる。
- 瞬間移動（旗で移る、読み込み）のときは `before` も同じ値にする。しないと、1コマだけ線を引いて飛ぶ。
- カメラは描画の速さで動かす。60Hzの値をそのまま使うと、144Hzの画面でカクつく。

## 4.3 記録と再生

`Game.record` に命令がたまっている。これを書き出せば記録、読んで `step` に渡せば再生になる。

- 最初に、世界の種と版を書く。地形の作り方が変わったら、記録は使えない。そのことが分かるように、開始時の照合値も入れる。
- 最後の照合値を一緒に残せば、**そのまま回帰テスト**になる。
- 最初の1刻みを取りこぼす不具合を出した。記録の開始と、最初の命令の前後をテストする。
- 速くするための書き換え（並列化、範囲をしぼる）は、必ず「照合値が同じ」を合格の条件にする。速さの変更が、怖くなくなる。

## 4.4 GPUで計算するとき 【実測：CPUと完全一致、Vulkan / DX12、RTX / 内蔵Radeon】

- CPU版を正解にし、GPU版は毎回CPU版と比べる。許す誤差は0。
- 整数だけ。処理の順番、ワークグループの順番、subgroupの大きさで結果が変わる書き方をしない。
- 同じシェーダーでもDX12だけ値が違うことがあった。つながっている全部のGPUと、両方のAPIで回す。
- **結局、ゲームではCPU版を使った。** 足元の高さがすぐ使え、読み戻しの遅れがなく、予算の3ms以内（平均2.2〜2.5ms。いちばん遅い1%は3.3〜3.9msで超える）だったため。「GPUのほうが速い」は、結果を次のコマで使うゲームでは、当てはまらないことが多い。

## 4.5 保存

```rust
use serde::{Deserialize, Serialize};
use std::{fs, io::Write, path::Path};

/// 版を上げたら、前の版の形を残して、下の `upgrade` に読み替えを1つ足す
#[derive(Serialize, Deserialize, Clone, PartialEq, Debug)]
pub struct Save {
    pub version: u32,
    pub tick: u32,
    pub at: [i32; 3],
    /// 倒した木など。番号ではなく位置で残す（番号は、物を足すとずれる）
    pub felled: Vec<[i32; 2]>,
    /// 後から足した欄。古い保存では、既定値になる
    #[serde(default)]
    pub money: i64,
}
pub const VERSION: u32 = 2;

#[derive(Deserialize)]
struct Head {
    version: u32,
}
#[derive(Deserialize)]
struct SaveV1 {
    tick: u32,
    at: [i32; 3],
    felled_ids: Vec<u32>,
}

/// 古い版の番号を位置へ直す表は、版を上げるときに書き出して、ゲームに入れておく
pub fn load(text: &str, old_trees: &[[i32; 2]]) -> Result<Save, String> {
    // 知らない欄は読み飛ばされるので、版だけを先に読める
    let head: Head = ron::from_str(text).map_err(|e| format!("保存が読めません：{e}"))?;
    match head.version {
        VERSION => ron::from_str(text).map_err(|e| format!("保存が壊れています：{e}")),
        1 => {
            let o: SaveV1 = ron::from_str(text).map_err(|e| format!("古い保存が壊れています：{e}"))?;
            let felled = o.felled_ids.iter().filter_map(|i| old_trees.get(*i as usize).copied()).collect();
            Ok(Save { version: VERSION, tick: o.tick, at: o.at, felled, money: 0 })
        }
        v => Err(format!("この版では読めない保存です（版 {v}）")),
    }
}

/// 書いている途中で落ちても、前の保存が残るように、別の名前で書いてから置き換える
pub fn write(path: &Path, s: &Save) -> Result<(), String> {
    let err = |e: std::io::Error| format!("保存できません：{e}");
    let text = ron::to_string(s).map_err(|e| e.to_string())?;
    let tmp = path.with_extension("tmp");
    let mut f = fs::File::create(&tmp).map_err(err)?;
    f.write_all(text.as_bytes()).and_then(|_| f.sync_all()).map_err(err)?;
    drop(f);
    fs::rename(&tmp, path).map_err(err)
}
```

### 実際に出した不具合から
- **物を番号で覚えない。** 木を11本減らしたら番号がずれ、古い保存で違う木が倒れた。位置か、変わらない名前で残す。
- 保存の失敗を黙って捨てない。書けなかったら、終わる前に止めて理由を出す。
- 読み込んだ値を信じない。現場の番号、列の長さ、量の範囲を確かめる。
- 地形のような大きいデータは「元の形との差」だけを、同じ値の連続をまとめて残す。
- 作りかけの状態（倒れる途中、演出の途中、早送り中）を保存したらどうなるか、を1つずつ試す。
- 前の版の保存は消さない。読めなくても、ファイルは残す。
- 自動の確認は「保存 → 読み込み → 照合値が一致 → そのまま続きを遊ぶ」まで。

## 4.6 協力プレイの土台 【一般。通信は未実装】

命令を同じ順番で全員に配れば、世界は全員の手元で同じになる（ロックステップ）。送るのは操作だけなので、地形がどれだけ大きくても通信量は変わらない。その代わり、上の決まりを1つでも破るとずれる。

| 方式 | 向いているもの | 苦手 |
|---|---|---|
| 命令を配る（ロックステップ） | 地形、街、工場、RTS。変わる量が多い | 途中参加（全データの写しが要る）、操作の遅れ |
| サーバーが結果を配る | RPG、アクション。変わる量が少ない | 物が多いと通信量が増える |
| 両方 | 世界は命令、人の動きは結果 | 作りが複雑 |

1人用のうちにやっておくと得なこと：プレイヤーを1人と決めつけない、完成や開通の判定を画面ではなく刻みの中で全員の位置から決める、命令に `player` と `seq` を持たせる。

## 4.7 車、人、当たり判定

物理エンジンを使わず、自作した。掘った直後の地形にそのまま沿わせるため。【設計の理由。Rapier などとの比較はしていない】

- 足元の高さは、車体の下の数点で調べて面を当てる。**調べる点が壁に入ると、壁の上（山の表面）の高さが混ざり、車が山の上へ飛ぶ。** 壁の点は数えず、めり込んだら来た方向へ押し戻す。
- 動ける向きを試すとき、「ほとんど0の動き」は成功と数えない。その場でもがき続ける。
- 抜け出せない姿勢がないことをテストする。いろいろな位置と向きに置き、前後左右のどれかで必ず動けることを確かめる。
- 壁に当たったら、止めるのではなく壁に沿って滑らせる。**滑った先でも、段差と当たりをもう一度確かめる。**
- 当たり判定は見た目の車体より少し小さく。大きいと、置き場から出られない。
- 小物は「人も車も止める」「人だけ止め、車が当たると倒れる」「踏んで通れる」の3種に分けると自然になる。
- 岩を消すかどうかを中心の1点だけで決めると、端を掘っても残る。広がり全体で確かめる。

広い開けた地面と箱や球の当たりなら、Bevy用の物理エンジン（avian、bevy_rapier）を使うほうが早い。**自分の使うBevyの版に対応しているかを、先に確かめる。**【一般】
