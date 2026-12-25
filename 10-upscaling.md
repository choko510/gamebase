# 10. 小さく描いて拡大する：TAA、FSR、DLSS

## 10.1 組み立て

```
3Dのカメラ → 小さな画像（光の強さのまま、16bit小数）
        → 時間で重ねる（TAA / FSR / DLSS）
        → 画面の大きさの板に貼る（階調は、ここで1回だけ）
        → 文字とUIは等倍で
```

```rust
use bevy::{
    anti_alias::taa::TemporalAntiAliasing,
    camera::{Hdr, RenderTarget, visibility::RenderLayers},
    core_pipeline::tonemapping::{DebandDither, Tonemapping},
    prelude::*,
    render::{camera::MipBias, render_resource::TextureFormat, view::NoIndirectDrawing},
    window::PrimaryWindow,
};

const SCREEN: RenderLayers = RenderLayers::layer(1);

#[derive(Component)]
pub struct Eye;
#[derive(Component)]
pub struct Canvas;

/// 描く画素の割合（0.5〜1.0）
#[derive(Resource)]
pub struct Scale(pub f32);

/// 3D は小さい画像へ描き、画面には、それを貼った板と文字だけを出す
pub fn setup_canvas(mut commands: Commands) {
    commands.spawn((
        Eye,
        Camera3d::default(),
        Camera { order: -1, ..default() }, // 画面用のカメラより先に描く
        // 光の強さのまま画像に描く。階調は、拡大したあとで付ける
        Tonemapping::None,
        DebandDither::Disabled,
        Msaa::Off,
        TemporalAntiAliasing::default(),
        // 種類が多く、1種類の数が少ない場面でだけ速くなる。必ず測って決める
        NoIndirectDrawing,
        Transform::from_xyz(0.0, 2.0, 8.0),
    ));
    // 階調は、画面用のカメラが掛ける。文字はそのあとに等倍で乗る
    commands.spawn((Camera2d, Hdr, Tonemapping::TonyMcMapface, IsDefaultUiCamera, Msaa::Off, SCREEN));
    commands.spawn((Canvas, Sprite::default(), SCREEN));
}

pub fn fit_canvas(
    mut commands: Commands,
    scale: Res<Scale>,
    windows: Query<&Window, With<PrimaryWindow>>,
    mut images: ResMut<Assets<Image>>,
    eyes: Query<Entity, With<Eye>>,
    mut canvas: Query<&mut Sprite, With<Canvas>>,
    mut last: Local<(UVec2, f32)>,
) {
    let Some(w) = windows.iter().next() else { return };
    let full = w.physical_size();
    // 表示倍率だけが変わることもあるので、一緒に見張る
    if full.min_element() < 16 || eyes.is_empty() || *last == (full, scale.0 * w.scale_factor()) {
        return;
    }
    *last = (full, scale.0 * w.scale_factor());
    let size = (full.as_vec2() * scale.0).round().as_uvec2();
    let image = images.add(Image::new_target_texture(size.x, size.y, TextureFormat::Rgba16Float, None));
    for e in &eyes {
        commands.entity(e).insert((
            RenderTarget::Image(image.clone().into()),
            // 素材は、拡大したあとの細かさに合わせて読む。TAA で重ねるので、さらに少し細かく
            MipBias(scale.0.log2() - 0.5),
        ));
    }
    for mut s in &mut canvas {
        s.image = image.clone();
        s.custom_size = Some(Vec2::new(w.width(), w.height()));
    }
}
```

上は、TAAとふつうの引き伸ばしだけの最小の形。ゲーム本体は、貼るところで輪郭に沿った拡大と、自作の階調を掛けている。

- **`MipBias` を忘れない。** 小さく描くと、素材も粗い段が選ばれる。`log2(割合) - 0.5` で、元の細かさに戻す。
- 自分で `textureSampleGrad` を呼ぶ所には、`MipBias` が効かない。`exp2(view.mip_bias)` を傾きに掛ける。
- 画面の大きさが同じで、表示倍率だけが変わることがある。両方を見張る。
- `MainPassResolutionOverride`（Bevy標準のDLSSが使う方式）は、このゲームでは、霧、環境の陰、接触影が正しく動かなかった。だから3Dを丸ごと小さな画像へ描いている。

## 10.2 どれを選ぶか

| | 動く環境 | 1440pの手間【実測】 | 向き |
|---|---|---|---|
| TAA ＋ 引き伸ばし | すべて | 小さい | 最初はこれだけでいい |
| FSR 3.1 | すべて（DLL不要の移植を使った） | 約1.3ms | 2番目に入れる |
| DLSS | NVIDIA RTX | 約1.7ms（モデルK）、約3.2ms（M） | 規約の確認が要る |

初期設定は「DLSS → FSR → 標準」の順に、使えるものを自動で選ぶ。途中で失敗したら、次へ落とす。**人がすでに選んだ設定は変えない。**

![上から標準、FSR 3.1、DLSS](img/upscale.jpg)

### DLSSの注意
- 規約への同意と、名前の表記は、**人が決める**。SDKやDLLを公開のリポジトリに入れない。
- cargo の feature で切り替え、なしでも組み立てられるようにする。CIと、ほかの人のために。
- 呼び出しのクレート、SDK、wgpu の版が組になっている。**Bevyの版に合う wgpu 用の版**を使う。新しい版は使えないことがある。
- モデル（プリセット）で、画質も速さも大きく変わる。Performance モードにすると別のモデルに替わり、かえって遅くなった。

## 10.3 「入れたら速くなる」ではなかった

DLSSとFSRを入れた直後、標準より遅くなった。理由：

1. 標準も、もともと小さく描いて拡大していた。減る画素は約2割しかない
2. 1コマの約6割は、画素の数と関係がなかった（頂点、影、CPU）
3. DLSS自体に、1.7〜3.2msかかる

**入れる前に、画面を小さくして測る**（[5章](05-performance.md#どこが詰まっているかを先に決める)）。小さくしても速くならないなら、拡大では速くならない。
それでも入れる価値はあった。葉、電線、足場の細い線と、日陰のざらつきは、はっきり良くなった。

## 10.4 ぼやけと、ぎらつき

「DLSSがないと、全体がぼやける。でもジャギジャギして目に刺さる」という指摘の原因は、別々の2つだった。

- **ぼやけ**：4Kの画面で、縦横半分（1920×1080）しか描いていなかった。どの拡大方法でも、縦横が半分以下になると甘くなる。2200×1238へ増やした。
- **刺さる**：素材の粒の明暗が強すぎた（[7章](07-materials.md#710-やりすぎの失敗粒が目に刺さる)）。拡大とは関係がない。

締める強さ（鮮鋭化）：標準の拡大 0.45 → 0.9、FSR 0.2 → 0.5。これより強くすると、縁がぎらつく。DLSSは自分で締めるので、足さない。

**描く画素を増やすのが先、締めるのは後。** 逆にすると、ぼやけた絵のノイズだけが目立つ。

## 10.5 輪郭に沿った拡大（標準用）

まわりの12点から輪郭の向きを求め、その向きに沿って伸ばした窓で混ぜる。考え方は AMD の FSR 1（EASU）。全文は [`assets/shaders/upscale.wesl`](https://github.com/choko510/Satomichi/blob/main/assets/shaders/upscale.wesl)。

要点は、混ぜるときの**尺度**。光の強さのまま混ぜると、明るい点が輪郭を食う。階調を掛けてから混ぜると、曲線が12回要る。目で見た明るさに近く、元へ戻せる軽い式で混ぜ、最後に1回だけ階調を掛ける。

```wgsl
fn at(c: vec3<f32>) -> vec3<f32> { return sqrt(c / (0.6 + max(c.r, max(c.g, c.b)))); }
fn back(v: vec3<f32>) -> vec3<f32> {
    let c = v * v;
    return c * 0.6 / max(1.0 - max(c.r, max(c.g, c.b)), 1e-3);
}
```

最後に、元の4点の最小と最大からはみ出さないように止める。止めないと、縁に白黒の線が出る。

## 10.6 残像を出さない

時間で重ねる方式は、すべて「前のコマで、この点はどこにあったか」を使う。**動く物すべてに、正しいモーションベクターが要る。** 後付けは大変なので、動く物を作るときに一緒に作る。

| 物 | どうするか |
|---|---|
| `Transform` で動く物 | Bevyが出す |
| 頂点シェーダーで動く葉、旗、水 | 前の時刻で同じ式をもう一度計算し、差を出す |
| 崩れる、流れる地面 | 「1刻みでどれだけ動いたか」の画像を作り、頂点で引く |
| 透ける粉じん、煙 | 出せない。やわらかく薄くする。くっきりした粒は、不透明で描く |
| 瞬間移動、場面の切り替え | 過去を捨てる（6m以上飛んだら、または世界が替わったら） |

流れる土は、直す前は、石が横に尾を引いていた。**静止画では絶対に分からない。** カメラと物の両方を動かし、連続したコマを並べて見る。

## 10.7 にじみ（ブルーム）の順番

にじみは、小さい絵に掛けるほうが軽い。でも、FSRとDLSSは、画面の大きさの絵を返す。
そこで、小さい絵で「にじみを掛けた後 − 前」を取り出し、大きい絵に足した。手間は約0.1ms。
とても明るい灯りの縁で、16bit小数の引き算がずれて点が出たので、明るい所だけ、まわりの平均を下回らないようにした。
