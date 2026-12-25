# 2. プロジェクトの作り

## 2.1 クレートの分け方

```
crates/
  sim_core/   ゲームの決まり。Bevy に依存しない。テストの主役
  game/       Bevy。描画、入力、UI、音
assets/       素材。LICENSES.md に入手元と規約
tools/        素材を作る、撮る、配布する、のスクリプト
reference/    使う版の Bevy のソース（git には入れない）
replays/      操作の記録
shots/        固定視点の画像
```

**決まりを Bevy から切り離す**利点は、エンジンの乗り換えだけではない。

- テストに画面もGPUもいらず、すぐ終わる。
- 決まりだけを `opt-level = 3` にできる（2.2節）。
- 「見た目の値を、決まりの計算に混ぜる」事故が、型の段階で起きない。

ジャンルが変わっても同じ。RPGなら `sim_core` は戦闘と持ち物と会話の進み、シミュレーターなら街や工場の計算になる。

## 2.2 Cargo の設定

```toml
[workspace]
resolver = "3"
members = ["crates/*"]
exclude = ["reference", "vendor"]

[profile.dev]
opt-level = 1                 # 自分のコードは、組み立ての速さを優先
debug = "line-tables-only"

[profile.dev.package."*"]
opt-level = 3                 # 依存（Bevy、画像、音）は最初の1回だけなので、最適化する
debug = false

[profile.dev.package.sim_core]
opt-level = 3                 # 重い計算だけは、開発中も速く

[profile.release]
incremental = true            # 手元で繰り返し測るため。配布には使わない
debug = false

[profile.dist]                # 配布用
inherits = "release"
incremental = false
lto = "thin"
codegen-units = 1
```

```toml
# .cargo/config.toml   組み立ての最後の工程を速くする
[target.x86_64-pc-windows-msvc]
linker = "rust-lld.exe"
```

```toml
# Bevy は完全に固定し、理由をコメントで残す。Cargo.lock も必ずコミットする
bevy = { version = "=0.20.1", features = ["jpeg", "wav", "ktx2"] }
```

- 依存を1つ足すたびに「なぜ要るか」「Bevy に依存するか」「どの版の wgpu か」を1行書いた。版を上げるとき、ここがそのまま確認表になる。
- 直しが必要な外部クレートは `vendor/` に写して `[patch.crates-io]` で差し替え、直した箇所と「元で直ったら消す」と書く。
- 開発だけで使う `dev` feature（ファイル監視など）は、配布版に入れない。

### 組み立てで実際に困ったこと
- 組み立てを途中で止めたら、差分用の一時ファイルが壊れて意味の分からないエラーが出た。`cargo clean -p 該当クレート` だけで直る。全部消すと、Bevy から組み直しで長く待つ。
- `git archive | tar x` で前の版を取り出すと、ファイルの日時が古く、cargo が「変わっていない」と判断する。`tar -m` で今の日時にする。
- 前の版と比べるときは、作業フォルダの外へ取り出し、別の `target` を使う。

## 2.3 アプリの骨組み

状態、実行の順番、プラグインの切れ目を最初に決める。後から直すと全部のファイルに触ることになる。

```rust
use bevy::prelude::*;

/// 画面の状態。読み込み → 題字 → 遊ぶ
#[derive(States, Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
pub enum Page {
    #[default]
    Loading,
    Title,
    Play,
}

/// 遊んでいる間だけある、止めるかどうかの状態
#[derive(SubStates, Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
#[source(Page = Page::Play)]
pub enum Pause {
    #[default]
    Run,
    Menu,
}

/// 1コマの中の順番。プラグインどうしは、この名前だけを約束にする
#[derive(SystemSet, Debug, Clone, PartialEq, Eq, Hash)]
pub enum Step {
    /// 操作を、命令に変える
    Input,
    /// 命令を、世界に反映する
    Apply,
    /// 世界の変化を、見た目に写す
    Show,
}

pub struct GamePlugin;
impl Plugin for GamePlugin {
    fn build(&self, app: &mut App) {
        app.init_state::<Page>()
            .add_sub_state::<Pause>()
            .configure_sets(Update, (Step::Input, Step::Apply, Step::Show).chain())
            .configure_sets(FixedUpdate, Step::Apply.run_if(in_state(Pause::Run)))
            .add_systems(OnEnter(Page::Play), spawn_world);
    }
}

fn spawn_world(mut commands: Commands) {
    // Play を出ると、子どもごと自動で消える。片づけの関数を書かなくてよい
    commands.spawn((Name::new("世界"), DespawnOnExit(Page::Play), Transform::default(), Visibility::default()));
}
```

- **プラグイン同士は `SystemSet` の名前だけを約束にする。** ほかのプラグインの関数名を `.after()` に書くと、名前を変えるたびに壊れる。
- 遊んでいる間だけある物には `DespawnOnExit(Page::Play)`。やり直し、題字へ戻る、読み込みで「前の世界の残り」が出る不具合が、ほぼこれで消える。
- それでも残る物がある。**`Resource` と `Local` は自動では消えない。** 「つかんでいる物」「時刻の早送り」「前の現場の目印」が、読み込みの後に残る不具合を何度も出した。世界を入れ替える番号（`epoch: u32`）を1つ持ち、各プラグインが「番号が変わったら捨てる」と決めると漏れにくい。
- `add_plugins` や `add_systems` に渡せるタプルは大きさに上限がある（0.20.1 では、プラグイン15個、システム20個まで）。入れ子のタプルに分ける。

## 2.4 起動を速くする 【実測：8.3秒 → 2.9秒】

| 直したこと | 前 → 後 |
|---|---|
| 作った地形をファイルにとっておく | 3.5秒 → 0.03秒 |
| 森を1コマ6区画ずつ作るのをやめ、並列にまとめて作る | 2.8秒 → 0.03秒 |
| `App` を作る前に、別スレッドで世界と素材の準備を始める | 描画の準備（約1秒）と重なる |
| 絵をGPU用（BC7）に変換してとっておく | 初回だけ5.3秒 |

**とっておいた物を使い回す判定**が大事。`build.rs` で計算側のソース全体の照合値を求め、環境変数として埋め込む。ソースが1文字でも変われば作り直す。版の数字を手で上げる方式は、必ず忘れる。

```rust
// build.rs の考え方：src の全ファイルを、決まった順に読んで1つの値にする
// println!("cargo:rustc-env=SIM_SOURCE={hash:016x}");
// 読む側：ファイルの先頭の値が env!("SIM_SOURCE") と違えば捨てて作り直す
```

書くときは別名で書いて置き換える（[4章の保存](04-simulation.md#45-保存)と同じ）。途中で落ちたファイルを次の起動で読まないため。

### 最初の数秒の引っかかりを消す
シェーダーは、初めて使う瞬間に組み立てられる。放っておくと、遊び始めの数秒がガタガタになる。**待っている数を数え、0が続くまで読み込み画面にする。**

```rust
use bevy::{
    prelude::*,
    render::{Render, RenderApp, render_resource::PipelineCache},
};
use std::sync::{Arc, atomic::{AtomicUsize, Ordering::Relaxed}};

/// 準備を待っているシェーダーの数。描画側の世界と共有する
#[derive(Resource, Clone, Default)]
struct Left(Arc<AtomicUsize>);

/// 何コマ続けて、待ちが 0 だったか
#[derive(Resource, Default)]
pub struct Calm(pub u32);
impl Calm {
    pub fn ready(&self) -> bool {
        self.0 > 12
    }
}

pub struct WarmPlugin;
impl Plugin for WarmPlugin {
    fn build(&self, app: &mut App) {
        let left = Left::default();
        app.insert_resource(left.clone()).init_resource::<Calm>().add_systems(Update, |l: Res<Left>, mut c: ResMut<Calm>| {
            c.0 = if l.0.load(Relaxed) == 0 { c.0 + 1 } else { 0 };
        });
        if let Some(r) = app.get_sub_app_mut(RenderApp) {
            r.insert_resource(left).add_systems(Render, |c: Res<PipelineCache>, l: Res<Left>| l.0.store(c.waiting_pipelines().count(), Relaxed));
        }
    }
}
```

- 0になった直後に、次の種類が増えることがある。だから「12コマ続けて0」で判定する。
- 上限（60秒など）を付ける。想定外の環境で、永久に読み込み画面にしないため。
- 最初に見えない物（夜の灯り、車内、水中）は、読み込み中に1回だけ画面の隅に描いておく。

## 2.5 重い計算を裏へ回す

```rust
use bevy::tasks::{AsyncComputeTaskPool, Task, block_on, poll_once};

/// 重い計算は別のスレッドへ。結果が出るまで、前の結果で描き続ける
#[derive(Resource, Default)]
pub struct Baking {
    task: Option<Task<Vec<u32>>>,
    pub done: Vec<u32>,
    /// 最後に計算したときの入力。同じなら計算し直さない
    key: Option<IVec2>,
}

pub fn bake(mut b: ResMut<Baking>, cam: Query<&Transform, With<Camera3d>>) {
    if let Some(t) = &mut b.task {
        let Some(v) = block_on(poll_once(t)) else { return };
        b.task = None;
        b.done = v;
    }
    let Some(c) = cam.iter().next() else { return };
    let key = (c.translation.xz() / 32.0).floor().as_ivec2();
    if b.key == Some(key) {
        return;
    }
    b.key = Some(key);
    // 計算に要る分だけを写して渡す。世界への参照は持ち込めない
    b.task = Some(AsyncComputeTaskPool::get().spawn(async move { (0..1 << 16).map(|i| crate::core::hash3(key.x, i, key.y, 0)).collect() }));
}
```

- 計算に要る分だけを写して渡す。写しが大きいときは、変わらない部分を `Arc` で使い回す。
- **入力が同じなら計算しない**。`key` の比較を付け忘れると、何も変わらないのに毎回計算し、結果をGPUへ送り直す。坑内の光で実際にやっていて、1回約3msの引っかかりになっていた。
- 結果を世界に戻すのは、必ず元のスレッドで1か所から。
- 決まりの計算（結果が全員で同じでないといけないもの）には使わない。終わる時刻がPCごとに違うため。

## 2.6 メモリ

- 16GB以上のPCでも、組み立てとゲームとBlenderを同時に動かすと仮想メモリを使い切る。39.1GBのうち38.5GBまで使って落ちた。順番に動かす。
- 焼いた草の頂点を1点56バイトから32バイトへ詰めて、約690MBを半分にした。向きは2つの16bit、色は4つの8bit、UVは16bitで足りる。
- 絵はBC7（1画素1バイト）にすると、そのままの1/4。変換は初回だけ。
- GPU側の形の置き場は、大きくなるときに余りが増えやすい。刻みを小さくすると余りが減る。

```rust
/// 形を置くGPUのメモリの刻み。既定では、大きくなるときに余りが増えやすい
pub fn tight_meshes(app: &mut App) {
    use bevy::render::{RenderApp, mesh::allocator::MeshAllocatorSettings, slab_allocator::SlabAllocatorSettings};
    if let Some(r) = app.get_sub_app_mut(RenderApp) {
        r.insert_resource(MeshAllocatorSettings {
            slab_allocator_settings: SlabAllocatorSettings { max_slab_size: 128 << 20, large_threshold: 64 << 20, growth_factor: 1.25, ..default() },
            ..default()
        });
    }
}
```
