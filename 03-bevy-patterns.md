# 3. Bevy 0.20 の組み立て方

Bevy は版が上がるたびに、名前が大きく変わる。**この章の名前は 0.20.1 のソースで確かめ、載せたコードは組み立てて動かした。** 別の版を使うなら、まずその版のソースを手元に置いて検索すること。

```powershell
git clone --depth 1 --branch v0.20.1 https://github.com/bevyengine/bevy reference/bevy
```

調べる順番：`examples/` → `_release-content/migration-guides/` → クレートのソース → docs.rs（同じ版）。
コンパイルエラーが出たら、名前を推測で変えず、`rg "pub struct それらしい名前" reference/bevy/crates` で探す。

## 3.1 何をどれで伝えるか

| 伝えたいこと | 使うもの | 例 |
|---|---|---|
| たくさん起きる。まとめて順番に処理したい | `Message`（`MessageWriter` / `MessageReader`） | ダメージ、足音、土が動いた場所 |
| まれに起きる。1つの物に関わり、すぐ反応したい | `EntityEvent` ＋ observer（`On<T>`） | 倒れた、扉が開いた、ボタンが押された |
| 部品が付いた・外れた | observer（`On<Add<T>>` など） | 光源が付いたら影の設定を足す |
| ずっと続く状態 | `Component` / `Resource` | 燃えている、夜である |
| 画面や章の切り替え | `States` / `SubStates` | 題字、遊ぶ、止める |
| 物どうしの関係 | `ChildOf`、自作の `#[relationship]` | 装備、効果、乗っている人 |

```rust
/// 次に読む人へまとめて渡す知らせ（たくさん起きる、順番に処理したいもの）
#[derive(Message, Clone, Copy)]
pub struct Hit {
    pub target: Entity,
    pub power: i32,
}

/// その場で反応する出来事（まれに起きる、1つの物に関わるもの）
#[derive(EntityEvent)]
pub struct Died {
    pub entity: Entity,
}

#[derive(Component)]
pub struct Health(pub i32);

pub fn take_hits(mut hits: MessageReader<Hit>, mut q: Query<&mut Health>, mut commands: Commands) {
    for h in hits.read() {
        let Ok(mut hp) = q.get_mut(h.target) else { continue };
        if hp.0 <= 0 {
            continue; // 同じコマで2回倒れない
        }
        hp.0 -= h.power;
        if hp.0 <= 0 {
            commands.trigger(Died { entity: h.target });
        }
    }
}

pub fn on_died(e: On<Died>, names: Query<&Name>, mut commands: Commands) {
    info!("{} が倒れた", names.get(e.entity).map_or("だれか", |n| n.as_str()));
    commands.entity(e.entity).despawn();
}

pub struct FightPlugin;
impl Plugin for FightPlugin {
    fn build(&self, app: &mut App) {
        app.add_message::<Hit>().add_systems(FixedUpdate, take_hits.in_set(Step::Apply)).add_observer(on_died);
    }
}
```

落とし穴：

- observer は**その場で**走る。何千回も起きるものに使うと、順番が読みにくく、並列にもならない。
- `commands` は次の区切りまで反映されない。上の例の `hp.0 <= 0` の確かめがないと、同じコマの2発目でもう一度「倒れた」が起きる。
- `FixedUpdate` が1回も走らないコマがある。描画側（`Update`）の「押した瞬間」を固定刻みの中で直接見ると、取りこぼしや二重が起きる（[4章](04-simulation.md#42-固定刻みと補間)）。

## 3.2 画面なしで試す

```rust
let mut app = App::new();
app.add_plugins((MinimalPlugins, FightPlugin));
let e = app.world_mut().spawn((Name::new("的"), Health(10))).id();
app.world_mut().write_message(Hit { target: e, power: 6 });
app.world_mut().write_message(Hit { target: e, power: 6 });
app.world_mut().write_message(Hit { target: e, power: 6 });
// 実時間を待たず、固定の刻みだけを1回進める
app.world_mut().run_schedule(FixedUpdate);
app.world_mut().flush();
assert!(app.world().get_entity(e).is_err());
```

`MinimalPlugins` だけなら、窓もGPUも開かない。描画に関わらない決まりは、全部この形で確かめられる。

## 3.3 0.20 で変わった、引っかかりやすい所

| 変わった所 | どうするか |
|---|---|
| シェーダーが WESL になった | `#import` → `import a::b;`、`#ifdef` → `@if(名前)`、`#{MATERIAL_BIND_GROUP}` → `constants::MATERIAL_BIND_GROUP`。命令のない普通の WGSL はそのまま動く |
| WESL の予約語 | `from`、`where`、`patch`、`self` などを変数名にすると落ちる。`where_` のように逃がす |
| 透ける素材 | `ScreenSpaceTransmission` を `Camera3d` に自分で付けないと、屈折が出ない |
| `Tonemapping::None` | 何もせず素通しになった。色調整も掛からない。曲線だけ切りたいなら `Tonemapping::Linear` |
| 字の大きさ | 既定が `FontSize::Rem(1.0)`。画面全体の字の大きさを1か所で変えられる。固定したいなら `FontSize::Px(20.)` |
| UIのボタン | 古い `Button` と `Interaction` は非推奨。`ui_widgets` の `Button` と、`Hovered`、`Pressed` を使う |
| 部品の observer | `On<Add, A>` → `On<Add<A>>` |
| `MeshTag` | `MeshTag(1)` → `MeshTag::new(1)` |
| 文字入力 | `EditableText` だけでは動かず、`TextInput` も要る |

日本語の字：**既定の書体には日本語がなく、四角になる。** 実際に試して確かめた。最初から書体を1つ同梱し、`TextFont` に必ず指定する。規約の軽い SIL OFL のものが扱いやすい。

## 3.4 問い合わせ（Query）の書き方

- プレイヤーを `single()` で取らない。1人用でも、2人目、観戦、ボットで必ず困る。`iter()` で書いておけば何も変わらない。
- 毎コマ全部を回さない。`Changed<T>`、`Added<T>`、`run_if(resource_changed::<T>)`、`run_if(on_timer(..))` でしぼる。ただし `Changed` は「`DerefMut` したか」しか見ない。同じ値を書いても変わったことになる。`set_if_neq` を使うか、比べてから書く。
- 何千もの相手を毎回見るときは `par_iter_mut()`。処理が軽いと、分ける手間のほうが高い。測って決める。
- 部品を付け外しすると、物の置き場が移る。毎コマ付け外しするなら、`bool` を持つ1つの部品にするほうが軽い。【一般】

## 3.5 自作の素材（マテリアル）

光、影、霧は Bevy のものを使い、**色と粗さと凹凸だけを自分で作る**のが、いちばん手間に合う。`ExtendedMaterial<StandardMaterial, 自作>` を使う。

```rust
use bevy::{
    mesh::MeshVertexBufferLayoutRef,
    pbr::{ExtendedMaterial, MaterialExtension, MaterialExtensionKey, MaterialExtensionPipeline, MeshPipelineKey},
    render::render_resource::*,
    shader::ShaderRef,
};

/// 使い込まれた塗装。光の計算、影、霧は、もとの StandardMaterial のものをそのまま使う
#[derive(Asset, TypePath, AsBindGroup, Clone, Debug, Default)]
pub struct Worn {
    /// 塗装の色。頂点の色を陰などに使うので、素材の色は別に渡す
    #[uniform(100)]
    pub tint: LinearRgba,
    /// x 土ぼこり、y 塗装のはげ、z 雨だれの強さ（0〜1）、w 焼いた絵があれば 1。
    /// 絵がないと真っ白な絵が代わりに入り、全部が「角」になってはげるので、印がいる
    #[uniform(100)]
    pub skin: Vec4,
    /// 焼いた絵：R 空の見え方、G 出っぱった角、B すき間。貼る座標は UV0
    #[texture(101)]
    #[sampler(102)]
    pub atlas: Option<Handle<Image>>,
}
pub type WornMat = ExtendedMaterial<StandardMaterial, Worn>;

impl MaterialExtension for Worn {
    fn fragment_shader() -> ShaderRef {
        if std::env::var_os("DEMO").is_some() { "shaders/demo.wesl".into() } else { "shaders/worn.wesl".into() }
    }
}

/// 葉や草のように何枚も重なるもの向け。先に描いた深さと同じ画素だけを塗り、隠れた葉の光を計算しない
pub fn only_visible(d: &mut RenderPipelineDescriptor, key: MeshPipelineKey) {
    let prepass = d.vertex.shader_defs.contains(&"PREPASS_PIPELINE".into());
    if !prepass
        && key.contains(MeshPipelineKey::DEPTH_PREPASS)
        && let Some(ds) = &mut d.depth_stencil
    {
        ds.depth_compare = Some(CompareFunction::Equal);
        ds.depth_write_enabled = Some(false);
    }
}
```

- `#[uniform(100)]` のように、番号は100から。それより下は `StandardMaterial` が使う。
- **`Option<Handle<Image>>` が `None` だと、真っ白な絵が代わりに入る。** 「白＝何もなし」になるように決めておくか、印を渡す。載せた見本でも、絵のない球が全面はげた。
- 頂点の色（`COLOR_0`）があると、`StandardMaterial` は色に掛け算する。陰や濡れを頂点の色で運ぶなら、もとの色は別に渡す。
- 抜き（葉、金網）や、頂点を動かす素材は、**先に深さを描く段と影の段にも同じシェーダーを渡す**。片方だけだと、影が四角になる、黒い筋が出る。
- 深さを先に描く段と本番の段で、同じ頂点が同じ位置になるとは限らない。両方の出口に `@invariant` を付ける。付けずに「深さが等しい画素だけ塗る」をすると、画素がまだらに抜ける。
- 組み込みのシェーダーを少しだけ変えたいときは、`EmbeddedAssetRegistry::insert_asset` で同じ名前の中身を差し替えられる。元の版と規約をファイルの先頭に書いておく。

## 3.6 描画側に手を入れる

- 描画は別の世界（`RenderApp`）で動く。小さな値のやり取りは `Arc<Atomic…>` を両方に入れるのがいちばん簡単（[2章](02-project-setup.md#24-起動を速くする-実測83秒--29秒)の `Left`）。
- 大きいデータは `ExtractResource` / `ExtractComponent` で毎コマ写る。大きな `Vec` を持たせない。
- GPUから読み戻すときは待たない。数コマ遅れて届く前提で作る。

## 3.7 データをコードの外へ

品物、敵、会話、調整する数字は、コードでなく `ron` などに出す。組み立て直しを待たずに試せる。

```rust
use bevy::{
    asset::{AssetLoader, LoadContext, io::Reader},
    prelude::*,
    platform::collections::HashMap,
};
use serde::Deserialize;

/// 品物の表。コードではなく ron に書き、組み立て直さずに直せるようにする
#[derive(Asset, TypePath, Deserialize, Debug)]
pub struct ItemTable(pub HashMap<String, ItemDef>);

#[derive(Deserialize, Debug, Clone)]
pub struct ItemDef {
    pub name: String,
    pub price: u32,
    #[serde(default)]
    pub attack: i32,
    #[serde(default = "one")]
    pub stack: u32,
}
fn one() -> u32 {
    1
}

#[derive(Default, TypePath)]
pub struct ItemLoader;
impl AssetLoader for ItemLoader {
    type Asset = ItemTable;
    type Settings = ();
    type Error = BevyError;
    async fn load(&self, reader: &mut dyn Reader, _: &(), _: &mut LoadContext<'_>) -> Result<ItemTable, BevyError> {
        let mut b = Vec::new();
        reader.read_to_end(&mut b).await?;
        Ok(ron::de::from_bytes(&b)?)
    }
    fn extensions(&self) -> &[&str] {
        &["items.ron"]
    }
}

pub struct ItemPlugin;
impl Plugin for ItemPlugin {
    fn build(&self, app: &mut App) {
        app.init_asset::<ItemTable>().init_asset_loader::<ItemLoader>();
    }
}
```

```ron
// assets/base.items.ron
({
    "herb": (name: "薬草", price: 8, stack: 99),
    "sword": (name: "剣", price: 120, attack: 7),
})
```

- 識別子（`"herb"`）と、見せる名前（`"薬草"`）を分ける。名前は変わるし、翻訳もする。
- **読み込んだ直後に、全部を確かめる。** 存在しない品物を指すドロップ表などは、遊んで気づくのでは遅い。`cargo test` で全データを読むテストを1つ作る。
- 開発中だけ `file_watcher` を付けると、保存した瞬間に反映される。

## 3.8 場面を書く

`bsn!` で、親子や部品をまとめて書ける（`examples/scene/bsn.rs`）。同じ形を何度も作るUIと小物に向く。このゲームでは普通の `spawn((...))` で書いたので、大きな場面での使い心地は確かめていない。
