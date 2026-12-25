# 5. 最適化

数値はすべて【実測】。RTX 4060 Ti 8GB、Ryzen 7 7700X、`--release`、フレーム生成なし。
**同じ直しが別のゲームで同じだけ効くとは限らない。** 使ってほしいのは数字ではなく、「どう測り、どの順に疑ったか」のほう。

## 5.1 結論：効いた順

| 直したこと | 効き目 | 見た目 |
|---|---|---|
| 葉を「先に描いた深さと同じ画素だけ」塗る ＋ 35mより遠い葉は軽い光の式 | 里の葉 8.4 → 2.5ms | 同じ |
| 葉の影を、影専用の軽い立体で描く | 6〜7msを占めていた段がほぼ消えた | ほぼ同じ |
| 3Dを小さく描いて拡大 ＋ 画質の段 | 坑内 25 → 16ms | わずかに甘い |
| 夕暮れに太陽と月が両方影を落としていたのをやめる | 17.4 → 12.7ms | 同じ |
| 間接描画を切る（`NoIndirectDrawing`） | 約4ms、遅い1%は約10ms | 同じ |
| 影を落とす灯りを、近い3つにしぼる | 上と合わせ、全視点が60fpsに | ほぼ同じ |
| 小さな部品と遠い細部は影を落とさない | 作業場で約2ms | 同じ |
| 草を区画ごとに焼いておき、毎コマ計算しない ほか（[PR #1](13-history.md)） | 平均 13.38 → 11.46、遅い1% 20.8 → 14.4ms | 同じ |
| 見えない頂点を送らない、半画素に届かない距離で形を間引く | 各視点 0.8〜1.6ms | 同じ |
| 土の流れを、動いたマスだけ計算 | 2.8 → 1.4ms | 照合値まで同じ |

共通点は「**見えないものを計算していた**」。隠れた葉、1画素より細かい三角形、二重の影、動いていない土。式を速くするより、要らない仕事を見つけるほうが、ずっと効いた。

## 5.2 計測の道具

```rust
#[derive(Resource, Default)]
pub struct Bench {
    pub frames: Vec<f32>,
}

/// 平均と、最も遅い1%の平均。平均だけだと、引っかかりが見えない
pub fn sum_up(frames: &mut [f32]) -> (f32, f32) {
    frames.sort_by(|a, b| b.total_cmp(a));
    let n = (frames.len() / 100).max(1);
    let mean = |v: &[f32]| v.iter().sum::<f32>() / v.len().max(1) as f32;
    (mean(frames), mean(&frames[..n]))
}

pub struct BenchPlugin;
impl Plugin for BenchPlugin {
    fn build(&self, app: &mut App) {
        // これがないと、窓が裏に回ったとき 60fps に抑えられ、いつも 16.7ms と出る
        app.insert_resource(bevy::winit::WinitSettings::continuous()).init_resource::<Bench>().add_systems(Update, measure);
    }
}
const SETTLE: f32 = 1.5;
const MEASURE: f32 = 4.0;
fn measure(time: Res<Time<Real>>, mut b: ResMut<Bench>, mut t: Local<f32>, mut exit: MessageWriter<AppExit>, calm: Option<Res<Calm>>) {
    if calm.is_some_and(|c| !c.ready()) {
        return; // シェーダーの準備が終わるまでは測らない
    }
    *t += time.delta_secs();
    if *t < SETTLE {
        return;
    }
    b.frames.push(time.delta_secs() * 1000.0);
    if *t > SETTLE + MEASURE {
        let (mean, slow) = sum_up(&mut b.frames);
        println!("平均 {mean:.2}ms  遅い1% {slow:.2}ms");
        exit.write(AppExit::Success);
    }
}
```

```rust
use bevy::render::view::screenshot::{Screenshot, save_to_disk};

pub struct View {
    pub name: &'static str,
    pub eye: Vec3,
    pub look: Vec3,
}

#[derive(Resource)]
pub struct Shots {
    pub views: Vec<View>,
    pub i: usize,
    pub wait: u32,
}

pub fn shoot(mut s: ResMut<Shots>, calm: Res<Calm>, mut cam: Query<&mut Transform, With<Camera3d>>, busy: Query<(), With<Screenshot>>, mut commands: Commands, mut exit: MessageWriter<AppExit>) {
    if s.i >= s.views.len() {
        // 書き終わるのを待ってから終わる
        if busy.is_empty() {
            exit.write(AppExit::Success);
        }
        return;
    }
    let v = &s.views[s.i];
    for mut t in &mut cam {
        *t = Transform::from_translation(v.eye).looking_at(v.look, Vec3::Y);
    }
    let path = format!("shots/{}.png", v.name);
    if !calm.ready() {
        s.wait = 0;
        return;
    }
    s.wait += 1;
    // 何コマも重ねてならす処理（TAA など）が落ち着くまで待つ
    if s.wait == 60 {
        commands.spawn(Screenshot::primary_window()).observe(save_to_disk(path));
    } else if s.wait > 64 {
        s.wait = 0;
        s.i += 1;
    }
}
```

### 測り方の決まり
1. **窓が裏に回ると、Bevyは60fpsに抑える。** 何をしても16.7msと出る。`WinitSettings::continuous()` と `PresentMode::AutoNoVsync` を付ける。これに気づくまでの計測は、全部やり直しになった。
2. 平均と一緒に**遅い1%**を見る。引っかかりは平均に出ない。
3. 視点を決めた直後の1.5秒は捨て、4秒測る。測っている間、カメラをゆっくり回す（止まっていると、見えている物が偏る）。
4. 前の版と今の版を**交互に**測る（A B A B）。同じ版でも、ほかのソフトの負荷で平均が1〜3ms、遅い1%が5ms以上ふれる。0.3ms以下の差は、何度も測らない限り「差なし」と書く。
5. 処理ごとの内訳を取る計測は、それ自体が数ms重い。コマの時間を測るときは切る。
6. 画質の段と画面の大きさを一緒に記録する。`--quality 2` だけでは画面は1440pのままだった。
7. 変えた後の数字が、前と**1桁も違わない**なら、測れていない（古い表を読んでいる）。

### どこが詰まっているかを、先に決める

| 試すこと | 速くなったら | 変わらなかったら |
|---|---|---|
| 画面を 480×270 にする | 画素が重い → 5.4節 | 頂点かCPUが重い → 5.5、5.6節 |
| 種類ごとに全部消す（草、影、霧、家…） | それが犯人。ただし**消えた分が上限** | 直さない。工夫しても0 |
| カメラを空に向ける | 見えている物が重い | 毎コマのCPU処理か、影が重い |

> 坑内は 480×270 で描いても 13.1 → 7.5ms にしかならなかった。1コマの約6割は、画素の数と関係がなかった。原因は、1,500万の頂点を2回ずつ計算していたこと。
> 「拡大（DLSS）を入れれば速くなる」と思っていたが、これでは速くならない。先に測っていれば分かった。

## 5.3 1コマの予算を先に決める

60fpsなら16.7ms。最初に割り振っておくと、足すときに迷わない。このゲームの配分：

| 段 | 上限 |
|---|---|
| 計算（土） | 3.0ms |
| 掘った形の作り直し | 1.5ms |
| 影 | 3.0ms |
| 地形と森 | 4.0ms |
| 光と霧 | 3.0ms |
| 仕上げ | 1.5ms |
| 合計 | 16.0ms |

これは作り始める前の割り振り。できあがったものは、平均で8〜13ms（標準1440p）。
60Hzの画面では、16.7msを1回超えるだけで1コマ落ちる。**平均の目標は、上限より3ms以上低く置く。**

## 5.4 画素を軽くする

- **3Dを小さく描いて拡大し、文字は等倍で描く。** 組み立て方は [10章](10-upscaling.md)。
- **葉のように重なるものは、深さを先に描いて、本番は同じ深さの画素だけ塗る。** 載せたコードの `only_visible`（[3章](03-bevy-patterns.md#35-自作の素材マテリアル)）。抜き（`discard`）を深さの段だけで済ませられるので、本番の段では抜かなくてよい。
- 遠い葉は、汎用の光の計算をやめる。汎用は影を2回、空を4回読む。日光、影、空、裏から透ける光を1回ずつ足す式に替えると、見分けがつかず、葉の多い森では3倍以上軽い。
- **割合の小さい素材は読まない。** 三方向貼りで重み0.07未満の向きは捨て、残りを割り戻す。先に0.07を引いておくと、境目に段が出ない。
- 高さで勝ち負けを決めて混ぜる地面では、割合が片寄ると負けた素材は1画素も見えない。その境目を計算して、読む前にやめる。

```wgsl
// `blend` は高さの模様（0〜1）で勝ち負けを決めるので、割合が片寄ると、負けたほうは1画素も見えない。
// その境目の割合。`gap` は、2枚の高さの差のいちばん大きい値
fn unseen(sharp: f32, gap: f32) -> f32 { return (0.5 - sharp * 0.5) / (1.0 + gap) - 0.002; }
```

- 遠くで1画素より細かくなる模様は計算しない。距離ではなく `fwidth` で判定すると、拡大や画角が変わっても正しい。
- **ノイズの式を、値を変えずに組み替える。** 8つの角の乱数で同じ計算をまとめると、手間が半分以下になった。値が同じなので、見た目を確かめ直さなくてよい。

```wgsl
// 8つの角の乱数は hash31 と同じ値。角どうしで同じ計算をまとめて、手間を半分以下にしてある
fn vnoise3(p: vec3<f32>) -> f32 {
    let i = floor(p);
    let f = p - i;
    let u = f * f * (3.0 - 2.0 * f);
    let a = fract(i * 0.1031);
    let b = fract((i + 1.0) * 0.1031);
    let x = vec4(a.x, b.x, a.x, b.x);
    let z = vec4(a.z, a.z, b.z, b.z);
    let xz = 2.0 * x * z + 31.32 * (x + z);
    let d0 = xz + a.y * (a.y + 31.32);
    let d1 = xz + b.y * (b.y + 31.32);
    let h = mix(fract((x + a.y + 2.0 * d0) * (z + d0)), fract((x + b.y + 2.0 * d1) * (z + d1)), u.y);
    let g = mix(h.xz, h.yw, u.x);
    return mix(g.x, g.y, u.z);
}
```

- 霧の段の数、環境の陰の質、接触影の調べる回数は、4Kでは半分にしても見分けにくい。TAAがならすため。「高」4Kで 25〜39fps → 61〜90fps にしたのは、描く画素と、この数字の見直し（霧48→20、SSAO 高→中、接触影16→8、影の段4→3、影を落とす灯り3→2）。

## 5.5 頂点と形を軽くする

### 見えない頂点を見つける
1点につぶして隠している草、画面の1画素より小さい三角形、3段あるのに中身が同じ面数の形。**どれも画面には出ないので、数えないと気づかない。** 計測に頂点の数を出しておく。

> 岩の1つが、3段とも26,612面だった。間引く処理が、離れた点のせいで働いていなかった。点を結合してから間引いて 2,600 / 420 / 80 面、ファイルは 9.7 → 3.0MB。

### 距離は「半画素」で決める
「30mで切り替え」のような勘の数字をやめ、**形のずれが画面の半画素に届かない距離**から軽い形にする。画角や解像度が変わっても正しく、切り替わりが見えない。

```rust
/// 許したずれ（m）まで、三角形を間引く。返すのは、新しい添え字
pub fn simplify(mesh: &Mesh, slip: f32) -> Option<Vec<u32>> {
    use meshopt::{SimplifyOptions, VertexDataAdapter, simplify_with_attributes_and_locks};
    let pos = mesh.attribute(Mesh::ATTRIBUTE_POSITION)?.as_float3()?;
    let nor = mesh.attribute(Mesh::ATTRIBUTE_NORMAL)?.as_float3()?;
    let idx: Vec<u32> = mesh.indices()?.iter().map(|i| i as u32).collect();
    let bytes: Vec<u8> = pos.iter().flatten().flat_map(|v| v.to_le_bytes()).collect();
    let points = VertexDataAdapter::new(&bytes, 12, 0).ok()?;
    // 位置だけで間引くと、角の陰影が崩れる。面の向きの違いも、同じだけのずれとみなす
    let extra: Vec<f32> = nor.iter().flatten().copied().collect();
    let how = SimplifyOptions::ErrorAbsolute | SimplifyOptions::Prune | SimplifyOptions::Permissive;
    Some(simplify_with_attributes_and_locks(&idx, &points, &extra, &[slip; 3], 12, &vec![false; pos.len()], 0, slip, how, None))
}
```

```rust
use bevy::camera::visibility::VisibilityRange;

/// ずれ 1m が、画面でちょうど半画素になる距離（m）
pub fn half_pixel(height_px: f32, fov_y: f32) -> f32 {
    height_px / (2.0 * (fov_y / 2.0).tan()) / 0.5
}

/// 形を、ずれが半画素に届かない距離で入れ替える。`steps` は（形、許したずれ m）で、近いものから
pub fn ranges(steps: &[(Handle<Mesh>, f32)], reach: f32, half: f32) -> Vec<(Handle<Mesh>, VisibilityRange)> {
    // 距離は原点から測るので、いちばん手前に来る端の分（reach）を足す
    let from: Vec<f32> = steps.iter().map(|s| if s.1 == 0.0 { 0.0 } else { s.1 * half + reach }).collect();
    let swap = |d: f32| if d == 0.0 { 0.0..0.0 } else { d..d * 1.12 + 2.0 };
    steps
        .iter()
        .enumerate()
        .map(|(i, (m, _))| {
            let end = from.get(i + 1).map_or(1e6..1e6, |d| swap(*d));
            // 前の段の消える範囲と、次の段の現れる範囲を同じにすると、網目が隙間なくかみ合う
            (m.clone(), VisibilityRange { start_margin: swap(from[i]), end_margin: end, use_aabb: false })
        })
        .collect()
}
```

- `VisibilityRange` は、範囲が重なるところを網目で入れ替える。前の段の終わりと次の段の始まりを**同じ範囲**にすると、隙間も二重もない。
- 家1棟が 99,000 → 29,000 → 13,000 → 4,300 → 1,400 枚。作るのは読み込み時に0.4〜0.7秒。谷の全景の頂点は 1,410万 → 1,030万。
- 影は、本体より1段軽い形で落とす。

### まとめて描く
- 同じ形と同じ素材は、Bevyが自動でまとめる。**素材を1つずつ作ると、まとまらない。** 色違いは、頂点の色、`MeshTag`、位置から作る乱数で出す。
- 似た岩を1つずつ別の形にしない。同じ形を回して大きさを変える。これで約1.9GB減った。
- 間接描画（GPUで見える物を選ぶ仕組み）は、物の種類が多く、1種類の数が少ない場面では逆に遅かった。`NoIndirectDrawing` をカメラに付けて切る。**Bevyの説明には「ふつうは遅くなる」とあるので、必ず測って決める。** カメラを作るときに付ける（後から付け外ししない）。

### 草と葉
- 区画ごとに、そこに生えうる種類だけを送る。全部の種類を送って、生えない所で1点につぶす作りは、頂点の計算を全額払う。森で 1,450万 → 1,130万。
- 毎コマ頂点で計算していた位置と向きを、区画ごとに1回だけ計算して焼いておく。風だけを毎コマ足す。
- 焼く作業は、カメラの行く先を先回りして、1コマに2区画まで。まとめて焼くと、走っている間に引っかかる（1回の最大 9.7 → 4.9ms）。

## 5.6 CPUと引っかかり

- **変わったときだけ計算し、変わったときだけGPUへ送る。** 坑内の光を、何も変わらないのに0.06秒ごとに計算し直していた。平均では見えず、1回約3msの引っかかりになっていた。
- 「変わったか」は中身の比較でなく、版の番号で見る（0.083 → 0.007ms）。
- 空の映り込みは、太陽、天気、目の高さが変わったときだけ作り直す（約0.9ms）。ただし、**準備が終わる前に作った真っ黒な絵を使い続ける**不具合を出した。準備中は作り続け、その後も60コマに1回は作り直す。
- 地形の形の作り直しは、数コマに分ける。近い所を先に。
- 1コマに使う上限を決めた待ち行列にすると、遅い1%が安定する。

## 5.7 VRAM

- 8GBのGPUでは、OSとほかのソフトの分を残し、ゲームは6.5GB以内と決めた（実測は約3.9GB）。あふれると、メインメモリとのやり取りが始まって急に遅くなる。【一般】
- 絵はBC7、草の頂点は1点32バイト、同じ形の使い回し、形の置き場の刻み（[2章](02-project-setup.md#26-メモリ)）。
- 種類が多い絵（葉、地面）は1枚の配列テクスチャにまとめる。素材が1つで済み、まとめて描ける。

## 5.8 測ったら効かなかったもの

ここに書いておけば、次に時間を使わなくて済む。

| 思ったこと | 測った結果 |
|---|---|
| AVX2 / AVX-512 で計算を速く | 縮むのは最大0.07ms。ばらつきに埋もれる |
| シェーダーの重複計算を手でまとめる（遠くの木、4か所） | 差なし。ドライバーがすでに省いている |
| ベルトの土、小石、小物の毎コマの処理 | 0.003ms、0.004ms、0.016ms |
| 天井の調べ直しが引っかかりの原因 | 0.1ms |
| 吹き付けの縁と履帯の跡の読み込み | 全部なくして0.1〜0.4ms |
| 家に遠い形がないから遅い | 家を全部消しても変わらない（この指摘の時点。後に頂点の数として直した） |
| DLSSで速くなる | もともと小さく描いて拡大していたので、減る画素は約2割。DLSS自体の手間で消えた |
| DLSSのPerformanceモードで速く | モデルが重いものに替わり、1.7 → 3.2ms で逆に遅い |
| 汎用の計算をGPUへ移す | 予算内に収まっていたので不要。読み戻しの遅れのほうが困る |

重複計算をまとめるのが無駄、という意味ではない。**ノイズの8つの角をまとめたのは効いた。** ドライバーが見抜ける形かどうかは、測らないと分からない。

## 5.9 画質を上げて重くなった分を、取り戻す

写真に近づける作業で、1コマが約5.5ms重くなった。値を下げずに戻した手順：

1. ノイズを、同じ値のまま軽い式に組み替える
2. 見えない素材、負ける素材を読まない
3. 三方向貼りの、割合の小さい向きを読まない
4. 遠くで見えない細かさを計算しない
5. 影は軽い形で、小さな部品は影を落とさない
6. 霧の段 20 → 16
7. 同じ形を使い回す

**どれも、見た目を画素ごとに比べて「差は風と水の動きだけ」を確かめてから入れた。** 比較の撮影では、時刻と風を固定できるようにしておくと楽になる。

残っている大きいもの（2026-12-24の測定）：太陽の影 1.2〜2.6ms、地面 1.5〜2.5ms、坑内の霧 1.2ms。
まだ解けていないもの：遅い1%が、測るたびにふれて16.7msを超えることがある。原因は分かっていない。
