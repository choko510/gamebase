# 7. 質感の作り方

素材の写真を貼っただけでは、リアルにならない。理由はいつも同じで、**写真1枚には、その物が置かれた事情が入っていない**から。
雨がどこを流れたか、どこを人が触ったか、どこに土がたまったか。それを、形と位置から計算して足す。

![箱から、使い込まれた機械になるまで](img/stages.jpg)

上の6枚は、この文書のために作った見本。形は[8章](08-models.md)の部品集、質感は7.3のシェーダー（段ごとに効果を止めたもの）。素材の写真は1枚も使っていない。1〜3は形、4〜6が質感の仕事。

## 7.1 層で考える

質感は、下から順に重ねる。順番を守ると、どの値を直せばいいかがすぐ分かる。

| 層 | 決めるもの | 何から決めるか |
|---|---|---|
| 1. 地 | 元の色、粗さ、金属か | 素材の種類 |
| 2. むら | 色と粗さの、大・中・小のゆらぎ | ノイズ3つ |
| 3. すり減り | 角のはげ、傷、こすれた光り | 出っぱり（焼いた絵のG） |
| 4. 流れたもの | 雨だれ、さびの筋 | 面の傾き、縦に長いノイズ |
| 5. 積もったもの | 土ぼこり、泥、苔、落ち葉 | 上向きの度合い、すき間（B）、地面からの高さ |
| 6. 濡れ | 暗く、つやを上げる | 雨、水ぎわからの距離 |

**粗さを忘れない。** 色だけにむらを付けても、光の当たり方が均一なら、印刷した板に見える。むら、はげ、ほこり、濡れのどれも、色と一緒に粗さを動かす。

## 7.2 位置の取り方で、半分決まる

| 物 | 模様の座標 | 理由 |
|---|---|---|
| 動く物（重機、車、武器、キャラクター） | 部品の座標 | 世界の座標だと、動いたとき模様がすべる |
| 動かない大きな物（壁、橋、崖） | 世界の座標 | となりの部品との境目で、汚れが切れない |
| 同じ形をたくさん置く物 | 部品の座標 ＋ 置いた位置の乱数 | 全部同じ汚れになるのを防ぐ |

- **描く順番の番号（`instance_index`）で乱数を作らない。** 視点が動くと番号が変わり、窓の灯りや汚れが入れ替わる。位置から作る。
- 世界の座標が大きいと、`f32` の細かさが足りず、ノイズが**四角い段**になる。64mごとに折り返して小さく保つ。`abs(fract(p / 64) * 64 - 32)` なら、折り返しなので継ぎ目が出ない。
- 面の向きから「横方向」を作ると、割り肌の石のように向きが細かく変わる面で、雨だれが等高線のように曲がる。向きを45度ごとに丸める。

## 7.3 使い込まれた塗装（そのまま動く見本）

ノイズ：

```wgsl
fn hash31(p: vec3<f32>) -> f32 {
    var q = fract(p * 0.1031);
    q += dot(q, q.zyx + 31.32);
    return fract((q.x + q.y) * q.z);
}
// 0〜1 の、なめらかなむら。1マスに1つの値
fn vnoise3(p: vec3<f32>) -> f32 {
    let i = floor(p);
    let f = p - i;
    let u = f * f * (3.0 - 2.0 * f);
    let x0 = mix(mix(hash31(i), hash31(i + vec3(1.0, 0.0, 0.0)), u.x), mix(hash31(i + vec3(0.0, 1.0, 0.0)), hash31(i + vec3(1.0, 1.0, 0.0)), u.x), u.y);
    let x1 = mix(mix(hash31(i + vec3(0.0, 0.0, 1.0)), hash31(i + vec3(1.0, 0.0, 1.0)), u.x), mix(hash31(i + vec3(0.0, 1.0, 1.0)), hash31(i + 1.0), u.x), u.y);
    return mix(x0, x1, u.z);
}
// 大きさの違うむらを3つ重ねたもの
fn fbm3(p: vec3<f32>) -> f32 {
    return vnoise3(p) * 0.53 + vnoise3(p * 2.03 + 17.1) * 0.27 + vnoise3(p * 4.11 + 5.3) * 0.2;
}
```

本体。Rust側の `Worn` は [3章](03-bevy-patterns.md#35-自作の素材マテリアル) に載せた。

```wgsl
import super::noise::{vnoise3, fbm3};
import bevy_pbr::render::{
    mesh_functions,
    mesh_view_bindings::view,
    pbr_fragment::pbr_input_from_standard_material,
    forward_io::{VertexOutput, FragmentOutput},
    pbr_functions::{apply_pbr_lighting, main_pass_post_lighting_processing},
};

// Rust 側の Worn と同じ並び
struct Worn { tint: vec4<f32>, skin: vec4<f32> }
@group(constants::MATERIAL_BIND_GROUP) @binding(100) var<uniform> worn: Worn;
@group(constants::MATERIAL_BIND_GROUP) @binding(101) var atlas: texture_2d<f32>;
@group(constants::MATERIAL_BIND_GROUP) @binding(102) var samp: sampler;

@fragment
fn fragment(in: VertexOutput, @builtin(front_facing) is_front: bool) -> FragmentOutput {
    var pbr = pbr_input_from_standard_material(in, is_front);
    let p = in.world_position.xyz;
    // 模様は、部品の座標で付ける。世界の座標だと、動いたとき模様がすべる
    let m = mesh_functions::get_world_from_local(in.instance_index);
    let d = p - m[3].xyz;
    let q = vec3(dot(d, m[0].xyz), dot(d, m[1].xyz), dot(d, m[2].xyz)) / dot(m[1].xyz, m[1].xyz);
    let up = saturate(pbr.world_normal.y);
    let steep = 1.0 - up;

    // 1. 焼いた絵：R 空の見え方、G 出っぱった角、B すき間。絵のない小さな部品は、頂点の色を使う
    var open_ = 1.0;
    var corner = 0.0;
    var nook = 0.0;
@if(VERTEX_COLORS) {
    open_ = in.color.r;
    corner = in.color.g * 0.32;
    nook = (1.0 - in.color.r) * 0.7;
}
@if(VERTEX_UVS_A) {
    if (in.uv.x > -0.5 && worn.skin.w > 0.5) {
        let b = textureSampleGrad(atlas, samp, in.uv, dpdx(in.uv), dpdy(in.uv));
        open_ = b.r;
        corner = smoothstep(0.06, 0.4, b.g);
        nook = b.b;
    }
}
    // StandardMaterial は頂点の色も掛けてしまうので、渡した色から始める
    var base = worn.tint.rgb;
    var rough = pbr.material.perceptual_roughness;
    var metal = pbr.material.metallic;

    // 2. 色と粗さのむら。大きなむら n、中くらい fine、細かい grain
    let n = fbm3(q * 2.3);
    let fine = vnoise3(q * 21.0);
    let grain = vnoise3(q * 74.0);
    base *= mix(0.9, 1.07, n);
    rough *= mix(0.82, 1.14, n);
    // 日の当たる上の面ほど、色があせる
    base = mix(base, vec3(dot(base, vec3(0.3, 0.6, 0.1))) * 1.1, 0.16 * mix(0.5, 1.0, up) * smoothstep(0.3, 0.7, n));

    // 3. 角の塗装のはげ。途切れさせるために、大・中・小のむらを足してからしきい値で切る
    let ragged = (vnoise3(q * 33.0) - 0.5) * 0.7 + (grain - 0.5) * 0.35 + (fbm3(q * 4.1 + 7.0) - 0.5) * 1.3;
    let hit = corner * (1.0 + ragged) * worn.skin.y * 1.5;
    let bare = smoothstep(0.42, 0.52, hit);
    let steel = smoothstep(0.62, 0.8, hit);
    base = mix(base, mix(vec3(0.085, 0.045, 0.026), vec3(0.05, 0.042, 0.038), fine), bare * 0.92);
    base = mix(base, vec3(0.42, 0.4, 0.37), steel);
    metal = mix(metal, 0.9, steel);
    rough = mix(mix(rough, 0.8, bare), 0.34, steel);

    // 4. 雨だれ：立った面を、横に細かく縦に長いむらで流す。すき間からは、さびが垂れる
    let side = dot(q, normalize(vec3(-in.world_normal.z, 0.0, in.world_normal.x) + vec3(1e-4, 0.0, 0.0)));
    let drips = fbm3(vec3(side * 11.0, q.y * 0.9, 3.0)) * 0.6 + vnoise3(vec3(side * 61.0, q.y * 2.3, 9.0)) * 0.4;
    // 全面に付けると、板の木目に見える。大きなむらで、出る所をしぼる
    let where_ = smoothstep(0.45, 0.65, fbm3(q * vec3(1.7, 0.5, 1.7) + 21.0));
    base *= 1.0 - smoothstep(0.5, 0.8, drips) * where_ * steep * 0.3 * worn.skin.z;
    base = mix(base, vec3(0.07, 0.038, 0.02), smoothstep(0.52, 0.72, drips) * steep * smoothstep(0.1, 0.5, nook) * 0.6 * worn.skin.z);

    // 5. 土ぼこり：上の面にうすく、すき間と足もとに厚く
    let low = smoothstep(0.7, 0.0, q.y + (n - 0.5) * 0.5);
    let settle = up * up * 0.34 + nook * 0.62 + low * 0.34;
    let dust = saturate(settle * smoothstep(0.18, 0.62, n * 0.8 + fine * 0.2)) * worn.skin.x;
    base = mix(base, vec3(0.2, 0.165, 0.12) * mix(0.75, 1.15, fine), dust * 0.72);
    metal *= 1.0 - dust * 0.8;
    rough = mix(rough, 0.95, dust);

    // 6. 遠くで、凹凸が1画素より細かくなった分は、粗い面とみなす。光の点のちらつきを防ぐ
    let dn = fwidth(pbr.N);
    rough = sqrt(saturate(rough * rough + min(dot(dn, dn) * 0.7, 0.45)));

    pbr.material.base_color = vec4(base, 1.0);
    pbr.material.metallic = metal;
    pbr.material.perceptual_roughness = clamp(rough, 0.06, 1.0);
    // 陰は、日光ではなく、空からの光にだけ掛ける
    pbr.diffuse_occlusion = min(pbr.diffuse_occlusion, vec3(open_));
    pbr.specular_occlusion *= mix(open_, 1.0, 0.3);
    var out: FragmentOutput;
    out.color = apply_pbr_lighting(pbr);
    out.color = main_pass_post_lighting_processing(pbr, out.color);
    return out;
}
```

読むときの要点：

- **はげは「大・中・小のむらを足してから、しきい値で切る」。** 角の値をそのまま使うと、角に沿った一様な帯になる。足してから切ると、途切れ途切れの、欠けた縁になる。しきい値を2つ使い、外側に下塗り、内側に鉄を出す。
- **雨だれは、横に細かく縦に長いノイズ。** 立った面にだけ出す。すき間（B）の下からは、さびを垂らす。
- **土ぼこりは3か所。** 上を向いた面にうすく、すき間に厚く、足もとに厚く。
- 陰は `diffuse_occlusion` へ。日光には掛けない。
- 最後の `fwidth(pbr.N)`。遠くで凹凸が1画素より細かくなった分を粗さに足す。**これがないと、手すりや屋根が光の点でちらつく。**

### 適量を決める

![雨だれのやりすぎと、しぼったあと](img/stages_near.jpg)

左下は、同じ式で強さと範囲だけが違う。全面に均等に付けると、鉄板が**板の木目**に見えた。直し方は「弱くする」ではなく「**出る場所をしぼる**」。大きなむらをもう1つ掛けて、出る所と出ない所を作った。

この形の失敗を何度もした。汚れの式を作ったら、必ず次を確かめる。

1. 等倍で見る（縮めた絵では、いつもちょうどよく見える）
2. 真ん中の広い面が、ほぼ無傷か
3. 何も知らない人が見て、別の物に見えないか

## 7.4 素材ごとの配合

ゲーム本体で使った作り方。数字は出発点として使い、自分の光で直す。

### 金属と塗装
- **鉄板のわずかな波打ち**：2.7/mの低いノイズで法線を0.05だけ傾ける。映り込みがゆがみ、鉄板らしくなる。
- **柚子肌**：74/mの細かいノイズで法線を0.028。吹き付け塗装の表面。近く（4〜12mで消す）だけ。
- 引っかき傷：1方向だけ極端に細かいノイズ（`q * vec3(4, 130, 9)`）の、上位の数%だけ。使い込んだ所に集める。
- 石はね：1マスに1粒の丸い点。
- はげた縁に、塗装の厚みの分の細い影を入れる。
- 地の金属は、粗さを0.65〜1.7倍に大きくふる。色はあまり変えない。くぼみにだけさび。
- ゴムは黒くしすぎない。白っぽくこすれ、溝に粉がたまる。

### さび、亜鉛めっき
- さびは2段。大きなむらで「さびる地域」を決め、細かいむらで縁を荒らす。色は暗い茶 `(0.05, 0.022, 0.011)` と橙 `(0.17, 0.08, 0.035)` を混ぜる。金属の値は0.1へ。
- ガードレールや柵は、真っ白にしない。色あせ、波の谷の黒い汚れ、下の縁の影、ところどころのさび。

### コンクリート（いちばん手間をかけた。9段）
1. セメントの肌が洗われて、砂と砂利が出る（上向きの面と角ほど）
2. 出てきた砂利を、1粒ずつ色と明るさを変えて
3. 型枠の肌に残った気泡の穴（立った面だけ）
4. 細いひび（`abs(むら - 0.5) < 0.004` の線。**出る地域を大きなむらでしぼる**）
5. 大きな色むら
6. 黒い汚れ：上面はまだらに、壁は上端から筋になって流れ、下ほど薄く
7. すみの汚れ
8. 水ぎわ：ぬれて黒く、藻で緑。いちばん上に、乾いた白い筋
9. 地衣（丸い斑点）と苔（角、継ぎ目、陰にこんもり）

![用水路のコンクリートと水](img/canal.jpg)

型枠で打った壁（トンネル、橋）は、さらに**板の目、打ち継ぎの線、しみ出しの筋**。まだらな灰色のノイズより、この「作られ方の跡」のほうがずっと効く。

### 木、しっくい、瓦、トタン
- 瓦は1枚ごとに焼き色を0.75〜1.55倍に変える。重なりの下に影。
- しっくいと板は、足元から90cmほどのはね泥と、軒からの雨だれ。
- トタンは、色あせ、さび、波の谷の汚れ。

### 布、内装
- しぼのある細かい法線（210/m、3.5m以内だけ）。手や足の触れる角だけ、すれて光る。

### ガラス
- **ガラスの色を明るくしない。** 日が当たると白い板になり、外が見えなくなる。
- ほとんど透明にして、浅い角度でだけ空を映す：`pow(1 - |視線・法線|, 5)`。
- 車内から見るときは、映り込みを切る。暗い車内から見るガラスに、明るい空は映らない。これを忘れると、景色が水色にかぶる。
- 素材の種類を番号で分ける作りでは、**ガラスがほかの質感の処理に巻き込まれて不透明になる**事故が起きる。透明度は最初に取っておき、最後に戻す。

### 看板、標識、動かない板
**ほぼきれいにする。** 重機用の「はねた泥」と「角のはげ」を看板にも同じ強さで付けたら、迷彩柄になった。大きな1枚の面では、頂点の色で持った「角」が面いっぱいに広がるため。
むらは±2%、雨だれは3%、下の20cmにだけうっすら土ぼこり。それで十分だった。

### 生き物の肌、毛、布の服 【未確認】
このゲームには人物がほとんど出ないので、試していない。考え方（大・中・小のむら、粗さを動かす、触れる所とたまる所を分ける）は同じはずだが、肌は光の透け、髪は専用の反射が要る。別に調べること。

## 7.5 地面

1枚の絵を敷くと、繰り返しと、のっぺりが同時に出る。次の部品を重ねる。

この節の関数は、ゲーム本体の `ground.wesl` からの写し。単独では動かず、次の入れ物と `side_uv`、ノイズ（7.3）、2枚の配列テクスチャ `tex_a`（色＋高さ）と `tex_b`（法線、粗さ、陰）を使う。

```wgsl
struct Surface {
    color: vec3<f32>,
    height: f32,
    normal: vec3<f32>,
    rough: f32,
    ao: f32,
    // 粒どうしの影（1 = 日なた）
    sun: f32,
}

struct Tri {
    p: vec3<f32>,
    dx: vec3<f32>,
    dy: vec3<f32>,
    n: vec3<f32>,
    w: vec3<f32>,
    dist: f32,
    // 目の向き（面から目へ）、太陽の向き、視差の効き（0〜1）
    v: vec3<f32>,
    l: vec3<f32>,
    deep: f32,
    // 画素とコマごとに変わる、0〜1の乱れ
    jit: f32,
}

struct Tap { a: vec4<f32>, b: vec4<f32>, sun: f32 }

// 面の向きごとの、貼る座標
fn side_uv(ax: i32, v: vec3<f32>) -> vec2<f32> {
    return select(select(vec2(v.x, -v.y), v.xz, ax == 1), vec2(v.z, -v.y), ax == 0);
}
```

### 三方向から貼る
上、横、奥の3方向から貼り、面の向きで混ぜる。崖でも伸びない。UVがいらないので、形が変わる地形に使える。割合の小さい向き（0.07未満）は読まない。

### 繰り返しを崩す
場所ごとに0〜6の番号をなめらかに振り、番号ごとに違う場所へずらした2枚を読む。境目は、混ぜるのでなく**高さで勝ち負け**を付ける。

```wgsl
// 繰り返し模様を崩すため、場所ごとにずらした2枚をまぜる。
// `vt` と `lt` は面に沿った目と太陽の向き、`depth` は凹凸の深さ（uv の単位、0 なら平ら）。
fn tap(layer: u32, uv0: vec2<f32>, dx: vec2<f32>, dy: vec2<f32>, vt: vec2<f32>, lt: vec2<f32>, depth: f32, jit: f32) -> Tap {
    var uv = uv0;
    let k = vnoise2(uv * 0.31 + f32(layer) * 7.3) * 6.0;
    let i = floor(k);
    let f = smoothstep(0.25, 0.75, k - i);
    let o1 = vec2(hash21(vec2(i, 1.7)), hash21(vec2(i, 9.2)));
    let o2 = vec2(hash21(vec2(i + 1.0, 1.7)), hash21(vec2(i + 1.0, 9.2)));
    var t: Tap;
    t.sun = 1.0;
    if (depth > 0.0) {
        let o = select(o1, o2, f > 0.5);
        let lod = max(log2(max(dot(dx, dx), dot(dy, dy)) * 4194304.0) * 0.5 - 0.5, 0.0);
        let px = sqrt(max(dot(dx, dx), dot(dy, dy))) + 1e-7;
        let r = dig_in(layer, uv + o, vt, depth, lod, px, jit);
        uv += r.xy;
        // 粒の影が1画素より短くなる遠くでは、調べない
        let far = smoothstep(1.0, 2.5, length(lt) * depth / px);
        if (far > 0.0) { t.sun = mix(1.0, self_shade(layer, uv + o, r.z, lt, depth, lod), far); }
    }
    if (f < 0.99) {
        t.a = textureSampleGrad(tex_a, tex_samp, uv + o1, layer, dx, dy);
        t.b = textureSampleGrad(tex_b, tex_samp, uv + o1, layer, dx, dy);
    }
    if (f > 0.01) {
        let a2 = textureSampleGrad(tex_a, tex_samp, uv + o2, layer, dx, dy);
        let b2 = textureSampleGrad(tex_b, tex_samp, uv + o2, layer, dx, dy);
        if (f >= 0.99) { t.a = a2; t.b = b2; } else {
            let s = smoothstep(-0.15, 0.15, f - 0.5 + (a2.a - t.a.a) * 0.4);
            t.a = mix(t.a, a2, s);
            t.b = mix(t.b, b2, s);
        }
    }
    return t;
}
```

### 近くも遠くも細かくする：`fine`
1枚の絵は、近くでは粗く、遠くではのっぺりする。**同じ絵を、別の大きさで回してもう一度読み、まわりの平均との比だけを掛ける。** 色の平均が変わらないので、明るさの調整がいらない。素材も増えない。写真に近づけたとき、いちばん効いた工夫の1つ。

```wgsl
// 同じ絵を別の大きさでもう1度読み、まわりの平均との比だけを取り出す。
// 1枚の絵だけだと、近くでは粗く、遠くではのっぺりする。色の平均は変えないので、明るさの調整はいらない
struct Fine { k: f32, h: f32, n: vec3<f32> }
fn fine(layer: u32, t: Tri, scale: f32) -> Fine {
    var ax = select(select(2, 1, t.w.y > t.w.z), 0, t.w.x > max(t.w.y, t.w.z));
    let k = 1.0 / scale;
    let uv0 = side_uv(ax, t.p) * k;
    let uv = vec2(uv0.x * 0.829 - uv0.y * 0.559, uv0.x * 0.559 + uv0.y * 0.829) + 0.37;
    let dx = side_uv(ax, t.dx) * k;
    let dy = side_uv(ax, t.dy) * k;
    let a = textureSampleGrad(tex_a, tex_samp, uv, layer, dx, dy);
    let m = textureSampleLevel(tex_a, tex_samp, uv, layer, 6.5);
    let d0 = textureSampleGrad(tex_b, tex_samp, uv, layer, dx, dy).rg * 2.0 - 1.0;
    // 回した分を戻す
    let d = vec2(d0.x * 0.829 + d0.y * 0.559, -d0.x * 0.559 + d0.y * 0.829);
    const LUMA = vec3(0.2126, 0.7152, 0.0722);
    var o: Fine;
    o.k = clamp(dot(a.rgb, LUMA) / max(dot(m.rgb, LUMA), 1e-3), 0.4, 1.6);
    o.h = a.a - m.a;
    o.n = select(select(vec3(d.x, d.y, 0.0), vec3(d.x, 0.0, -d.y), ax == 1), vec3(0.0, d.y, d.x), ax == 0);
    return o;
}
```

比は0.4〜1.6で頭打ちにする。止めないと、粒が目に刺さる（7.10）。

### 素材を高さで混ぜる
割合のまま混ぜると、半透明に重なった絵になる。**高い所（石の頭）が勝つ**ようにすると、土から石が顔を出す。

```wgsl
fn blend(a: Surface, b: Surface, k: f32, sharp: f32) -> Surface {
    let t = saturate((k - 0.5 + (b.height - a.height) * 0.5 * (1.0 - abs(k * 2.0 - 1.0))) / sharp + 0.5);
    var s: Surface;
    s.color = mix(a.color, b.color, t);
    s.height = mix(a.height, b.height, t);
    s.normal = mix(a.normal, b.normal, t);
    s.rough = mix(a.rough, b.rough, t);
    s.ao = mix(a.ao, b.ao, t);
    s.sun = mix(a.sun, b.sun, t);
    return s;
}
```

### 視差と、粒の影
高さの画像をたどって、見える点をずらす。絵が、でこぼこの形に見える。斜めから見る地面で効く。始まりをコマごとに少しずらすと、段がTAAで消える。

```wgsl
// 高さの画像をたどり、目に見える点までのずれを求める（視差）。`vt` は、面に沿った目の向き ÷ 面に垂直な成分。
// `px` は1画素の大きさ（uv の単位）。ずれが数画素しかない遠くでは、その分だけ荒く調べる
fn dig_in(layer: u32, uv: vec2<f32>, vt: vec2<f32>, depth: f32, lod: f32, px: f32, jit: f32) -> vec3<f32> {
    let n = min(7.0 + min(length(vt), 3.0) * 3.5, ceil(3.0 + length(vt) * depth / px * 0.6));
    let step = 1.0 / n;
    let d = -vt * depth * step;
    // 平均の高さがもとの面に重なるよう、少し浮かせたところから始める
    // 始まりをコマごとに少しずらし、石の側面に出る段を、残像をならす処理に消してもらう
    var q = uv + vt * depth * 0.45 - d * jit;
    var ray = 1.0 + step * jit;
    var h = textureSampleLevel(tex_a, tex_samp, q, layer, lod).a;
    var last = h;
    for (var k = 0; k < 26 && h < ray; k++) {
        last = h;
        q += d;
        ray -= step;
        h = textureSampleLevel(tex_a, tex_samp, q, layer, lod).a;
    }
    let after = h - ray;
    let before = ray + step - last;
    let w = after / max(after + before, 1e-4);
    return vec3(q - d * w - uv, mix(h, last, w));
}
```

見えた点から太陽へたどり、手前の粒の影も付ける。朝夕の低い光で、差が大きい。

```wgsl
// 見えた点から太陽へたどり、手前の粒の影に入っているかを調べる。
fn self_shade(layer: u32, uv: vec2<f32>, h: f32, lt: vec2<f32>, depth: f32, lod: f32) -> f32 {
    var s = 0.0;
    for (var k = 1; k <= 5; k++) {
        let t = f32(k) / 5.0 * (1.0 - h);
        let o = textureSampleLevel(tex_a, tex_samp, uv + lt * depth * t, layer, lod).a;
        s = max(s, (o - h - t) * (1.6 - f32(k) * 0.16));
    }
    return 1.0 - saturate(s * 4.5);
}
```

どちらも、ずれが1画素に届かない遠さでは計算しない。

### 高さの模様から、面の向きを作る
計算で作った模様（割れ目、溝、足跡）に、法線の画像なしで凹凸を付ける。

```wgsl
// 高さの模様から、面の向きのずれを求める（Mikkelsen 2010）
fn relief(p: vec3<f32>, n: vec3<f32>, h: f32) -> vec3<f32> {
    let px = dpdx(p);
    let py = dpdy(p);
    let r1 = cross(py, n);
    let r2 = cross(n, px);
    let det = dot(px, r1);
    return -(r1 * dpdx(h) + r2 * dpdy(h)) * sign(det) / max(abs(det), 1e-9);
}
```

**注意：低い周波数のむらに使うと、岩のこぶに見える。** 草地の起伏をこれで付けたら「なんかゴツゴツしてる」と言われた。地面の起伏は、形で作る。

### 濡れ
```wgsl
fn soak(s0: Surface, damp: f32) -> Surface {
    var s = s0;
    s.color *= mix(vec3(1.0), vec3(0.5, 0.51, 0.53), damp);
    s.rough = mix(s.rough, 0.24, damp * 0.85);
    return s;
}
```
色を半分に、粗さを0.24へ。これだけで、濡れて見える。低い所、水ぎわ、わだちに集める。水たまりの泥水は、黄土色で、映り込みは半分（まわりの木と崖にふさがれるため）。

## 7.6 岩と崖

- **割れ目は、線を引くのではなく「かたまりごとに面の向きを少し変える」。** 層の面と、それに直角に近い2方向でかたまりに分け、かたまりごとに法線をわずかに傾ける。線を引いただけの割れ目は、落書きに見えた。

```wgsl
// 岩の割れ目。層の面と、それに直角に近い2方向の割れ目で、岩は大小のかたまりに分かれている。
// かたまりごとに面の向きがわずかに違うので、角の立った割れ口に見える
struct Block { tilt: vec3<f32>, edge: f32, tone: f32 }
fn joints(p: vec3<f32>, size: f32, k: f32, open_: bool) -> Block {
    let q = p / size;
    let w = p + (vnoise33(q * 0.8 + k) - 0.5) * size * 0.8;
    let b = dot(w, vec3(0.28, 0.94, -0.16)) / (size * 0.62);
    let r = floor(b);
    let u = dot(w, vec3(0.86, -0.22, 0.46)) / size + hash21(vec2(r, k + 1.0)) * 7.0;
    let c = floor(u);
    let v = dot(w, vec3(-0.42, 0.18, 0.89)) / (size * 1.25) + hash21(vec2(r * 3.1 + c, k + 2.0)) * 7.0;
    let id = vec3(r, c, floor(v)) + k;
    var o: Block;
    o.tilt = vec3(hash31(id + 0.5), hash31(id + 11.5), hash31(id + 23.5)) - 0.5;
    o.tone = hash31(id + 41.5);
    let e = min(min(b - r, 1.0 - b + r) * 0.62, min(min(u - c, 1.0 - u + c), min(fract(v), 1.0 - fract(v)) * 1.25));
    // 開いた割れ目は一部だけ
    o.edge = 1.0;
    if (open_) { o.edge = e * size + 0.03 * smoothstep(0.35, 0.6, vnoise3(q * 0.7 + k + 90.0)); }
    return o;
}
```

- 開いた継ぎ目は、いくつかに1つ。どの層にも同じ間隔で筋が入ると、作り物に見える。
- 近くの細かい割れ目と、遠くから見える大きな模様を、両方入れる。くぼみを暗く、雨水の筋を足す。
- **苔は膜にしない。** なめらかな緑を重ねると、ペンキに見える。かたまりのノイズのしきい値で、粒の間から点々と広げる。
- 崖の足元：落ち葉は急な所ですべり落ちて、土と小石が出る。切り立った面の下に、落ちた石と草がたまる。**物がたまる場所を作ると、崖が「置いてある」感じが消える。**
- 近くで見る岩は、計算だけでは限界があった。実物の立体スキャン（CC0）を埋め込んだ（[9章](09-nature.md#93-岩)）。

![岩肌、砂利、水たまり、坑内を写真に近づけた前と後](img/photoreal.jpg)

## 7.7 道路

- **全部をひび割れさせない。** 手に入る舗装の写真は、ひびが写っているものが多い。そのまま敷くと、道が全部廃道になる。ひびのない部分だけを継ぎ合わせた絵を作り、ひびは傷んだ区間にだけ足す。
- 線は、少しかすれさせ、縁を荒らす。厚みの分だけ、わずかに明るい縁。
- 狭い山道には、線がない。現実にどうなっているかを、必ず調べる。
- 舗装と土の境目は、まっすぐ切らない。土がかぶさり、草が出る。

## 7.8 水

| 要素 | やり方 |
|---|---|
| 透けて見える底 | 画面に描いた絵を、少しずらして読む（屈折） |
| 深さの色 | 深いほど緑と青へ。浅い所は底の石を見せる |
| 映り込み | 画面の奥行きをたどって探し、画面の外は地形の高さと空で補う |
| 流れ | 2枚の模様を時間をずらして重ね、伸びる前に入れ替える |
| 泡 | 段差の下と、岩の下流だけ。流れに乗って消える |
| 水ぎわ | 地面のほうを濡らす。水面の縁はぼかす |

- 流れの模様の座標は「流れに沿った距離、中心からの横の距離」。世界の座標だと、曲がる所でゆがむ。
- **川用の決まりを、用水路にそのまま使わない。** 壁ぎわにだけ泡が出て消え、「壁から流れが出て壁に消える」ように見えた。水の種類ごとに、荒れ方を頂点で渡す。
- 段差では、水面を斜めの板でつながない。上の水面、落ちる幕、下の泡、の3つに分ける。
- 泡は白い紙くずになりやすい。小さく、半透明に、数を減らす。

![堰を落ちる水](img/canal_weir.jpg)

## 7.9 素材写真の扱い

- 入手元、規約、加工を `LICENSES.md` に、**取ったその日に**書く。CC0 のもの（Poly Haven など）が扱いやすい。
- 4枚を2枚にまとめる：A = 色RGB＋高さ、B = 法線XY、粗さ、陰。読む回数が半分になる。
- 高さは素材ごとに幅が違うので、0〜1に広げてそろえる。そろえないと `blend` の勝ち負けが偏る。
- BC7に変換し、縮小した絵（ミップ）も作る。初回に変換して保存する。
- 抜きのある絵（葉、金網）は、**透明な部分に近くの色を広げておく**。しないと、縁が黒くなる。

## 7.10 やりすぎの失敗：粒が目に刺さる

![左が直す前、右が直した後](img/glare.jpg)

写真との数値の差（細かさ）を詰めるために、草地と林の地面に2cmほどのむらを足した。数値は近づき、縮めた画像では合格した。4Kで遊ぶと「ジャギジャギして目に刺さる」。

原因は3つ重なっていた。

1. 明暗の差が4倍。現実の土の粒は、そこまで差がない
2. つやがあり、日なたで1粒ずつ光った
3. 画素より細かくなる距離で、弱めていなかった

直し方：草地は葉の絵を細かく重ねる形に替え、つやを消し、明るい側を頭打ちにした。

**細かさは、明暗の差ではなく、形で足す。** 数値が目標に近づいたときほど、等倍で、動かして見る。

## 7.11 確かめる順番

1. 灰色1色にして、形と光だけで見る。ここで変なら、質感では直らない
2. 地の色だけを付けて、目標の写真と中間の明るさを比べる
3. 層を1つずつ足し、1つごとに撮る。**足して良くならない層は、捨てる**
4. 朝、昼、夕、曇り、夜。1つの光だけで合わせると、ほかで崩れる
5. 近く（30cm）、ふつう（3m）、遠く（50m）
6. 歩きながらの連続したコマで、ちらつきを見る
7. 最後に、何も知らない人に見せる
