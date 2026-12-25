# 8. 3Dモデルを、今の見た目に仕上げるまで

すべてのモデルを、画面なしの Blender と Python で作った。手で動かした頂点は1つもない。
理由は「あとで全部作り直せる」から。実際、全部を2回作り直し、今は3代目になる。

![重機と小物の、作り直した後](img/models.jpg)

## 8.1 3つの世代で、何が分かったか

| 代 | やったこと | 分かったこと |
|---|---|---|
| 1 | 箱と円柱で形だけ | 遠くなら通用する。近寄ると、おもちゃ |
| 2 | 部品を足し、頂点の色に陰と角を持たせる | 小さな部品は良くなった。**大きな鉄板がのっぺりし、角のはげが板いっぱいに広がった** |
| 3 | 実物の写真を見て0から。丸み、扉、配管、内装まで。陰・角・すき間を1枚の絵に焼く | 近くで見られるようになった |

いちばんの学びは、**モデルが安っぽく見える原因は、面の数ではなく次の4つ**だったこと。

1. **角が鋭い。** 現実の物に、完全に鋭い角はない。面取りした角は光を拾い、細い明るい線になる。これだけで見違える
2. **比率が違う。** 記憶で作ると、必ず太く短くなる。実物の寸法を調べる
3. **つながり方がない。** 板が宙で終わる、棒が刺さっているだけ。溶接、ボルト、蝶番、口金が要る
4. **全部が同じ細かさ。** 広い無地の面と、細かい所が集まる場所の差がいる

## 8.2 手順

```
1. 調べる     実物の写真を、前・横・後ろ・真上・近く で見る。寸法を探す
2. 箱         寸法どおりの箱だけで、画面に置く。人と並べて大きさを見る
3. 形         比率、丸み、傾き。面取り。ここで灰色のまま撮って、合格にする
4. 部品       扉、窓、蝶番、取っ手、ボルト、配管。つながりを作る
5. 内側       窓から見える所。座席、レバー、床
6. 焼く       陰、角、すき間を1枚に
7. 遠い形     自動で間引く。小さな部品は、離れたら描かない
8. ゲームで撮る  下見ではなく、ゲームの光で。必ず等倍も見る
```

### 1. 調べる
- 写真は**見るだけ**にし、保存も、素材としての利用もしない。形を理解して、自分で作る。
- 実在の会社のロゴ、商品名、固有のデザインは写さない。「その種類の機械に共通する作り」を取り出す。作った会社の違うものを何枚も見ると、共通する所が見えてくる。
- 見る順番：全体の比率 → 部品のつながり → 表面の仕上げ → 汚れる所。
- 寸法は、必ず1つは確かな数字を探す（タイヤの径、ドアの高さ、全長）。残りは写真の比率から出す。

### 2〜3. 箱と形
- 最初に、人の大きさ（1.7m）の箱を横に置く。大きさの間違いは、細部を作った後では直せない。
- 灰色のまま、形だけで合格にする。**色と汚れで、形の悪さはごまかせない。**
- 完全な水平、垂直、左右対称を疑う。運転室のガラスは傾き、屋根は張り出し、下はすぼまる。

### 4. 部品
「何のためにあるか」を考えて置く。扉があれば、蝶番と取っ手とすき間がある。熱を出す箱には、放熱口がある。動く腕には、油圧の管が要る。
**ホースは両端がどこかに刺さっていて、少したるむ。** 途中で宙に消えるホースは、すぐ分かる。

### 5. 内側
1人称で乗るなら、内側は外側より大事。最初は外側だけ作り、運転席に座ったら何も見えなかった。
- ガラスは別の素材に。窓枠、ワイパーは、視線からはずす
- ハンドル、計器、レバー、座席、天井。見える所だけでいい

![運転席から見た景色](img/cabs.jpg)

## 8.3 道具：これだけで始められる

下の1ファイルで、宝箱を1つ作って、陰を焼き、glb に書き出す。Blender 5.3 で動かして確かめた。

```powershell
& "C:\Program Files\Blender Foundation\Blender 5.3\blender.exe" -b --factory-startup --python-exit-code 1 --python mini_kit.py -- out
```

```python
"""画面なしの Blender でモデルを作る最小の道具。
blender -b --factory-startup --python-exit-code 1 --python mini_kit.py -- 出力フォルダ"""
import bpy, bmesh, math, os, random, sys
from mathutils import Vector, Matrix
OUT = os.path.abspath(sys.argv[sys.argv.index("--") + 1])

def mat(name, rgb, rough=0.5, metal=0.0):
    """色は線形の値。名前は、ゲーム側で質感を選ぶ印にもなる"""
    m = bpy.data.materials.new(name); m.use_nodes = True
    b = next(n for n in m.node_tree.nodes if n.type == "BSDF_PRINCIPLED")
    b.inputs["Base Color"].default_value = (*rgb, 1); b.inputs["Roughness"].default_value = rough; b.inputs["Metallic"].default_value = metal
    return m

def round_(r, least=12):
    """丸い物の分割数。多角形と円のずれを 0.6mm までに抑える"""
    return max(least, min(80, math.ceil(math.pi / math.acos(1 - min(0.5, 0.0006 / max(r, 1e-4))))))

class Part:
    """形を足していき、最後に1つのメッシュにする部品。単位は m、前が -Y、上が Z"""
    def __init__(self, name): self.name, self.bm, self.mats = name, bmesh.new(), []
    def _take(self, t, m, at=Matrix(), bevel=0.0):
        if bevel:
            es = [e for e in t.edges if len(e.link_faces) == 2 and e.calc_face_angle(0) > 0.6]
            bmesh.ops.bevel(t, geom=es, offset=bevel, segments=4 if bevel >= 0.03 else 2, profile=0.6, affect="EDGES", clamp_overlap=True)
        bmesh.ops.transform(t, matrix=at, verts=t.verts)
        me = bpy.data.meshes.new("t"); t.to_mesh(me); t.free(); n = len(self.bm.faces); self.bm.from_mesh(me); bpy.data.meshes.remove(me)
        if m not in self.mats: self.mats.append(m)
        self.bm.faces.ensure_lookup_table()
        for f in self.bm.faces[n:]: f.material_index = self.mats.index(m); f.smooth = True
    def box(self, c, s, m, bevel=0.01):
        t = bmesh.new(); bmesh.ops.create_cube(t, size=1); bmesh.ops.scale(t, vec=s, verts=t.verts); self._take(t, m, Matrix.Translation(c), min(bevel, min(s) * 0.45))
    def cyl(self, a, b, r, m, bevel=0.0, n=None):
        a, b = Vector(a), Vector(b); d = b - a; t = bmesh.new()
        bmesh.ops.create_cone(t, cap_ends=True, segments=n or round_(r), radius1=r, radius2=r, depth=d.length)
        self._take(t, m, Matrix.Translation((a + b) / 2) @ Vector((0, 0, 1)).rotation_difference(d.normalized()).to_matrix().to_4x4(), bevel)
    def bolts(self, pts, d, r, m):
        """座金と六角の頭。向きを1本ずつ変えると、並べても作り物に見えない"""
        rnd = random.Random(len(pts)); d = Vector(d).normalized()
        for p in pts:
            p = Vector(p); self.cyl(p, p + d * r * 0.25, r * 1.5, m, n=14); t = bmesh.new()
            bmesh.ops.create_cone(t, cap_ends=True, segments=6, radius1=r, radius2=r * 0.93, depth=r * 0.8)
            self._take(t, m, Matrix.Translation(p + d * r * 0.6) @ Vector((0, 0, 1)).rotation_difference(d).to_matrix().to_4x4() @ Matrix.Rotation(rnd.random() * 2, 4, "Z"))
    def build(self):
        for e in self.bm.edges:
            e.smooth = not (len(e.link_faces) == 2 and e.calc_face_angle(0) > math.radians(38))
        me = bpy.data.meshes.new(self.name); self.bm.to_mesh(me); self.bm.free()
        for m in self.mats: me.materials.append(m)
        o = bpy.data.objects.new(self.name, me); bpy.context.scene.collection.objects.link(o)
        # 面取りした角の法線を、広い面にそろえる。これがないと、平らな板がふくらんで見える
        w = o.modifiers.new("w", "WEIGHTED_NORMAL"); w.keep_sharp = True; w.weight = 80
        return o

def bake(objs, path, size=1024, edge=0.03, samples=20):
    """R 空の見え方、G 出っぱった角、B すき間、を1枚の絵に焼く。edge は、面取りの幅の2倍くらいにする"""
    bpy.ops.object.select_all(action="DESELECT")
    for o in objs: o.select_set(True); o.data.uv_layers.new(name="atlas")
    bpy.context.view_layer.objects.active = objs[0]; bpy.ops.object.mode_set(mode="EDIT"); bpy.ops.mesh.select_all(action="SELECT")
    bpy.ops.uv.smart_project(angle_limit=math.radians(60), island_margin=0.0); bpy.ops.uv.select_all(action="SELECT"); bpy.ops.uv.average_islands_scale()
    bpy.ops.uv.pack_islands(margin_method="FRACTION", margin=2.0 / size); bpy.ops.object.mode_set(mode="OBJECT")
    img = bpy.data.images.new("atlas", size, size); img.colorspace_settings.name = "Non-Color"
    m = bpy.data.materials.new("bake"); m.use_nodes = True; nt = m.node_tree; nt.nodes.clear(); N, L = nt.nodes.new, nt.links.new
    out, em, mix, tex = N("ShaderNodeOutputMaterial"), N("ShaderNodeEmission"), N("ShaderNodeCombineColor"), N("ShaderNodeTexImage"); tex.image = img; nt.nodes.active = tex
    def ao(dist, inside=False):
        q = N("ShaderNodeAmbientOcclusion"); q.samples = 1; q.inside = q.only_local = inside; q.inputs["Distance"].default_value = dist; return q.outputs["AO"]
    def calc(op, a, b):
        q = N("ShaderNodeMath"); q.operation = op
        for i, v in enumerate((a, b)):
            if isinstance(v, (int, float)): q.inputs[i].default_value = v
            else: L(v, q.inputs[i])
        return q.outputs[0]
    # 薄い板の広い面は「裏が近い」だけで、角ではない。まわりで面の向きが変わる所だけを角とする
    bv, geo, dot = N("ShaderNodeBevel"), N("ShaderNodeNewGeometry"), N("ShaderNodeVectorMath"); bv.samples = 8; bv.inputs["Radius"].default_value = edge; dot.operation = "DOT_PRODUCT"
    L(bv.outputs[0], dot.inputs[0]); L(geo.outputs["Normal"], dot.inputs[1]); turned = calc("MULTIPLY", calc("SUBTRACT", 1.0, dot.outputs["Value"]), 2.5)
    L(calc("MULTIPLY", calc("ADD", ao(0.4), ao(1.4)), 0.5), mix.inputs[0]); L(calc("MULTIPLY", calc("SUBTRACT", 1.0, ao(edge, True)), turned), mix.inputs[1]); L(calc("SUBTRACT", 1.0, ao(0.05)), mix.inputs[2])
    L(mix.outputs[0], em.inputs[0]); L(em.outputs[0], out.inputs[0])
    keep = {o: [s.material for s in o.material_slots] for o in objs}
    for o in objs:
        for s in o.material_slots: s.material = m
    me = bpy.data.meshes.new("floor"); me.from_pydata([(-30, -30, -0.01), (30, -30, -0.01), (30, 30, -0.01), (-30, 30, -0.01)], [], [(0, 1, 2, 3)]); floor = bpy.data.objects.new("floor", me)
    s = bpy.context.scene; s.collection.objects.link(floor); s.render.engine = "CYCLES"; s.cycles.samples = samples; s.cycles.use_denoising = False; s.view_settings.view_transform = "Raw"
    bpy.ops.object.bake(type="EMIT", margin=3)
    bpy.data.objects.remove(floor)
    for o in objs:
        for q, k in zip(o.material_slots, keep[o]): q.material = k
    # 使わない UV を外す。残った絵の UV が 0 番になるので、シェーダーは in.uv で読む
    for o in objs:
        for l in [l for l in o.data.uv_layers if l.name != "atlas"]: o.data.uv_layers.remove(l)
    s.render.image_settings.file_format = "JPEG"; s.render.image_settings.quality = 93; img.save_render(path, scene=s)

def export(objs, path):
    bpy.ops.object.select_all(action="DESELECT")
    for o in objs: o.select_set(True)
    bpy.ops.export_scene.gltf(filepath=path, export_format="GLB", use_selection=True, export_apply=True, export_yup=True, export_animations=False)
    print(os.path.basename(path), sum(len(p.vertices) - 2 for o in objs for p in o.data.polygons), "面", os.path.getsize(path) // 1024, "KB")

if __name__ == "__main__":
    for o in list(bpy.data.objects): bpy.data.objects.remove(o)
    wood, iron = mat("wood", (0.16, 0.085, 0.04), 0.7), mat("iron", (0.12, 0.12, 0.125), 0.45, 0.9)
    p = Part("chest"); W, D, H = 0.9, 0.5, 0.42
    for k in range(4): p.box((0, 0, 0.06 + H * (k + 0.5) / 4), (W, D, H / 4 - 0.004), wood, 0.006)  # 板を1枚ずつ
    n = 9
    for k in range(n):  # ふたの丸み：板を弧に沿って並べる
        a = math.pi * (k + 0.5) / n; t = bmesh.new(); bmesh.ops.create_cube(t, size=1); bmesh.ops.scale(t, vec=(W, 0.086, 0.03), verts=t.verts)
        p._take(t, wood, Matrix.Translation((0, -math.cos(a) * D / 2 * 0.96, 0.06 + H + math.sin(a) * 0.17)) @ Matrix.Rotation(math.pi / 2 - a, 4, "X"), 0.005)
    t = bmesh.new(); bmesh.ops.create_cone(t, cap_ends=True, segments=40, radius1=1, radius2=1, depth=W - 0.05)  # ふたの横の板
    p._take(t, wood, Matrix.Translation((0, 0, 0.06 + H)) @ Matrix.Diagonal((1, D / 2 * 0.95, 0.16, 1)) @ Matrix.Rotation(math.pi / 2, 4, "Y"))
    for x in (-0.36, 0.36):  # 帯金と鋲
        p.box((x, 0, 0.06 + H / 2), (0.06, D + 0.012, H + 0.006), iron, 0.003); p.bolts([(x, -D / 2 - 0.006, 0.12 + 0.1 * k) for k in range(4)], (0, -1, 0), 0.009, iron)
    p.box((0, -D / 2 - 0.012, 0.44), (0.12, 0.02, 0.14), iron, 0.006); p.cyl((0, -D / 2 - 0.03, 0.42), (0, -D / 2 - 0.018, 0.42), 0.014, iron, 0.002)
    for x in (-0.4, 0.4): p.box((x, 0, 0.03), (0.07, D, 0.06), wood, 0.008)
    os.makedirs(OUT, exist_ok=True); o = p.build(); bake([o], os.path.join(OUT, "atlas_chest.jpg")); export([o], os.path.join(OUT, "chest.glb"))
```

![上のスクリプトが作る宝箱。2,816面](img/chest.png)

### 効いている所
- **`round_`**：丸い物の分割数を、半径から決める。円とのずれを0.6mmまでに抑える。細いパイプは12角形、大きなタイヤは80角形になる。「全部32角形」より、軽くてきれい。
- **`bevel`**：大きな丸みほど細かく割る。面取りの幅の目安は、鉄板で2〜6mm、鋳物で5〜15mm、樹脂のカバーで10〜30mm。
- **`WEIGHTED_NORMAL`**：面取りした角の法線を、広い面にそろえる。ないと、平らな板がふくらんで見える。
- **38度**：これより急な折れ目は鋭く、なだらかなら滑らかに見せる。
- **ボルトの向きを1本ずつ変える**：並んだボルトの角がそろっていると、作り物に見える。
- `--factory-startup`：手元の設定に左右されない。`--python-exit-code 1`：失敗を、失敗として返す。

### ゲーム本体で使った部品
これらを一度作っておくと、新しい物が速く作れる。全文は [`tools/blender/kit.py`](https://github.com/choko510/Satomichi/blob/main/tools/blender/kit.py)。

| 部品 | 中身 |
|---|---|
| `prism` | 横から見た輪郭を押し出す。車体、ブーム、屋根 |
| `lathe` | 輪郭を軸のまわりに回す。タイヤ、壺、柱、ろうそく立て |
| `tube` | 折れ線に沿った管。手すり、ホース、枝 |
| `loft` | 断面を並べてつなぐ。握り、曲がったカバー、剣のつか |
| `panel` | 穴のある板。窓枠、扉、盾 |
| `rim` | 輪郭に沿う丸い帯。窓のゴム、縁の折り返し |
| `pad` | ふくらんだ座面、クッション、樹脂のカバー |
| `batch` | 同じ形をたくさん。鎖、鋲、瓦、うろこ |
| `Face` | 面の上の座標。扉や窓を「面のこの位置」に置ける |
| `door`、`louvres`、`mesh_grille`、`slots`、`hose`、`pipes`、`handrail`、`ladder`、`weld`、`label` | 上を組み合わせた細部 |

どのジャンルでも使える形の土台を3つ。

```python
def arc(pts, r, n=7):
    """折れ線の輪郭の角を丸める。r は全部の角の半径か、角ごとの並び。"""
    R = r if isinstance(r, (list, tuple)) else [r] * len(pts); out = []
    for i, p in enumerate(pts):
        a, p, b = Vector(pts[i - 1]), Vector(p), Vector(pts[(i + 1) % len(pts)]); u, v = (a - p), (b - p); k = min(R[i], u.length * 0.49, v.length * 0.49)
        if k < 1e-4: out.append(tuple(p)); continue
        u, v = p + u.normalized() * k, p + v.normalized() * k
        out += [tuple(u.lerp(p, t).lerp(p.lerp(v, t), t)) for t in [j / (n - 1) for j in range(n)]]
    return out
def curve(pts, n=6):
    """点を通るなめらかな曲線（開いた線）。"""
    P = [Vector(p) for p in pts]; P = [P[0] * 2 - P[1]] + P + [P[-1] * 2 - P[-2]]; out = []
    for i in range(1, len(P) - 2):
        a, b, c, d = P[i - 1:i + 3]
        for j in range(n): t = j / n; out.append((b * 2 + (c - a) * t + (a * 2 - b * 5 + c * 4 - d) * t * t + (b * 3 - a - c * 3 + d) * t ** 3) * 0.5)
    return [tuple(v) for v in out + [P[-2]]]
def loft(p, rings, m, n=18, power=2.0, up=(0, 0, 1), cap=True):
    """中心、横の半径、縦の半径の並びをつないだ形。握り、蛇腹、曲がったカバーに使う。power が大きいほど四角い。"""
    C = [Vector(r[0]) for r in rings]; t = bmesh.new(); R = []; x = None
    for i, (c, a, b) in enumerate(rings):
        d = (C[min(i + 1, len(C) - 1)] - C[max(i - 1, 0)]); d = d.normalized() if d.length > 1e-7 else Vector((0, 0, 1))
        x = Vector(up).cross(d) if x is None else x - d * x.dot(d)
        if x.length < 1e-3: x = d.orthogonal()
        x.normalize(); y = d.cross(x); f = lambda q: math.copysign(abs(q) ** (2 / power), q)
        R.append([t.verts.new(C[i] + x * f(math.cos(k * math.tau / n)) * a + y * f(math.sin(k * math.tau / n)) * b) for k in range(n)])
    for a, b in zip(R, R[1:]):
        for k in range(n): t.faces.new((a[k], a[(k + 1) % n], b[(k + 1) % n], b[k]))
    if cap: t.faces.new(R[0][::-1]); t.faces.new(R[-1])
    bmesh.ops.recalc_face_normals(t, faces=t.faces); return p._take(t, m)
```

（`p` は `Part`。`mini_kit.py` に貼って、そのまま使えることを確かめた。）

### 面に部品を置く考え方
座標を世界で書くと、傾いた面に部品を置けない。**面ごとに「右、上、外」を持つ物**（`Face`）を作り、「この面の右へ30cm、上へ10cm、外へ2cm」で置く。扉、窓、計器、鋲、飾りが、どの向きの面にも同じ関数で付く。

## 8.4 焼く：陰、角、すき間

3つの値を1枚の絵のRGBに入れる。質感のシェーダー（[7章](07-materials.md#73-使い込まれた塗装そのまま動く見本)）が、これを読んで汚れを置く。

| 色 | 意味 | 求め方 | 使い道 |
|---|---|---|---|
| R | 空の見え方 | AO（0.4m と 1.4m の平均） | 陰 |
| G | 出っぱった角 | 内側へのAO × まわりで面の向きが変わる度合い | 塗装のはげ、光り |
| B | すき間 | 1 − AO（5cm） | 汚れ、さびの元、ほこり |

- AOを大小2つ混ぜる。小さいほうだけだと継ぎ目しか暗くならず、大きいほうだけだと部品の付け根がぼける。
- **Gに「面の向きが変わる度合い」を掛ける。** 掛けないと、薄い板は「裏が近い」だけで全面が角と判定され、全面がはげる。Blenderの Bevel ノードの法線と、元の法線の差で出す。
- 角の幅（`edge`）は、面取りの幅の2倍ほど。細いと、はげがほとんど出ない。見本でも、0.014 では何も起きず、0.034 で狙いどおりになった。
- 色は焼かない。色を焼くと、色違いごとに絵が要る。3つの値だけなら、1枚で全部の色に使える。
- 絵の大きさは、重機で4096、見本の発電機で2048。1mが何画素になるかで決め、同じ場面の物どうしでそろえる。
- 焼いた時間は、見本の発電機で数秒（GPU）。

### 小さな部品は、頂点の色で持つ
ボルト、ホース、レバーまで絵に入れると、UVが細切れになり、絵の大半が小物で埋まる。

- 16cmより小さい部品：頂点の色に、R=陰、G=角
- 大きい部品：絵
- 見分け方：小さい部品のUVを負にしておき、シェーダーで `uv.x > -0.5` なら絵を読む

頂点の色に「角」を入れるのは、**細い面（面取り）だけ**。広い面の頂点にも入れると、面全体に補間されて広がり、迷彩になる。

### 書き出しの落とし穴
使わないUVを外すと、残ったUVの番号がずれる。Blenderで2番目に作った `atlas` が、glbでは `TEXCOORD_0` になる。Bevyでは `in.uv_b` でなく `in.uv` で読むことになる。**絵が貼られないときは、glbの中身の番号を最初に見る。**

```python
# glb の中の属性を見る（追加の部品はいらない）
import json, struct
b = open("chest.glb", "rb").read(); n = struct.unpack("<I", b[12:16])[0]
for m in json.loads(b[20:20 + n])["meshes"]: print(m["name"], [sorted(p["attributes"]) for p in m["primitives"]])
```

## 8.5 遠い形

名前の頭で分ける約束にした。読み込む側が、名前を見て距離を付ける。

| 名前 | 使い方 |
|---|---|
| `fine_…` | 細部。離れたら描かない。**影も落とさない** |
| `near_…` / `far_…` | 近い形と遠い形を、別々に作ったもの。タイヤ、足まわり |
| なし | 自動で間引く（[5章](05-performance.md#55-頂点と形を軽くする)） |

- 自動の間引きは、法線と頂点の色のずれも一緒に見張る。位置だけだと、角の陰影が崩れる。
- 遠い形では、焼いた絵をやめて頂点の色に替える。間引くとUVの継ぎ目がずれて、絵が割れるため。
- 近い形と遠い形は、同じ場所に重なっている。陰を焼くとき、**互いの影にならないよう別々に焼く**。

面の数の実例（近い形）：掘削機24万、ショベル22万、荷物を積んだ軽トラ15万、家9.9万（遠くで1,400）。
「面が多いから重い」は、近い1台なら当てはまらない。重いのは、**遠くの物が同じ面数で描かれること**と、**小さな部品が影を落とすこと**だった。

## 8.6 動く部品

- 部品の原点を、**回転の軸**に置く。親子でつなぎ、ゲームでは角度を1つ変えるだけにする。
- 油圧の筒と棒は、別の部品にして、互いに相手の付け根を向かせる。長さは自然に合う。
- 回る物（タイヤ、刃）は、前のコマの角度からモーションベクターが出る。`Transform` で動かせば、Bevyが面倒を見る。頂点シェーダーで動かすなら、自分で前のコマの位置を渡す。
- 名前で探す（`"boom"`、`"wheel_0L"`）。番号や順番で探すと、モデルを直すたびに壊れる。
- 人や動物の骨の入ったモデル（スキン）は、このやり方では作っていない。glTFとBevyの `AnimationGraph` を使う（[14章](14-genres.md)）。

## 8.7 同じ物を並べない

- 家は3種を足して、同じ形が並ばないようにした。形の種類より、**屋根の色、向き、増築、置いてある物**の違いのほうが効く。
- 小物は、置いた位置の乱数で、向きを数度、大きさを数%、色を少し変える。
- 組で置く。コーンだけでなく、コーンとバー、はしごと脚立。生活の跡は、物の組み合わせで出る。

## 8.8 字、看板、標識

- 図の寸法を実物どおりに（お知らせの看板 1100×1400mm など）。比率が違うと、すぐ偽物に見える。
- 字は書体から形を起こすか、絵に焼く。書体の規約を確かめる。角を少し丸めると、看板の字に近づく。
- 看板は**ほぼきれい**に。汚しすぎが、いちばん多い失敗だった。

## 8.9 下見と、合格の決め方

Blenderの速い描画（EEVEE、画面なしで数秒）で、2枚ずつ並べて下見する。

- 前と、斜め後ろ
- 頂点の色を消した状態（形だけ）
- 画面の中での実際の大きさ

**最後は、必ずゲームの中で撮る。** Blenderの光で良く見えても、ゲームの光では、つやと明るさが違う。

確認の一覧：

- [ ] 人と並べて、大きさがおかしくない
- [ ] どの角も、光を拾う細い線がある
- [ ] 宙に浮いた部品、突き抜けた部品がない（下から、裏から見る）
- [ ] ホース、棒、鎖の両端が、何かにつながっている
- [ ] 広い面が、真っ平らすぎない（わずかな波、継ぎ目）
- [ ] 地面との境目に、陰と土がある
- [ ] 50m離れても、何か分かる
- [ ] 実物の写真と並べて、足りない部品を3つ言える（言えたら足す）

## 8.10 時間をかけすぎないために

- 1つを完璧にしてから次へ、ではなく、**1つで作り方を決め、残りはまとめて作り直す**。ショベルで決めて、残りの全部に広げた。
- 部品の関数は、2回目に使うときに作る。最初から汎用にしない。
- Blenderは1つずつ動かす。3つ同時に描かせたら落ちた。
- 主役（毎秒見る物）に手間を使う。背景の物は、シルエットと色で十分。

## 8.11 スキャンした素材、買った素材を使うなら

- 縮尺と、上の向き（Bevyは Y が上、-Z が前）を最初にそろえる。
- 明るさをそろえる。素材ごとに、焼き込まれた影の濃さが違う。平均の明るさを、自分の素材に合わせる。
- 面数を必ず見る。1つの岩が26,612面のまま3段になっていた例がある。
- 質感の計算（汚れ、苔、濡れ）を、自作の物と同じものを通す。**同じ汚れが付くと、出どころの違う物が、同じ世界の物に見える。**
