---
marp: true
class: invert
math: mathjax
paginate: true
footer: "https://computational-sediment-hyd.hatenablog.jp/"
style: |
  section {
    padding-top: 24px;             /* タイトル上端の位置 */
    justify-content: flex-start;   /* 本文を上詰め（既定は上下中央） */
    align-content: start;          /* 上詰め（現行のdefaultテーマはこちらで中央寄せ） */
  }
  section h1 {
    margin: 0 0 16px;              /* 下線と本文の間隔 */
    padding-bottom: 6px;
    font-size: 36px;
    line-height: 1.25;
    white-space: normal;           /* 幅を超えたら自動で改行 */
    border-bottom: 2px solid #ffffff;
  }
  /* 表紙など、通常配置に戻したいページ用 */
  section.lead { align-content: center; justify-content: center; }  /* 上下中央 */
  section.lead h1 { position: static; white-space: normal; border: none; }
  .right {
    text-align: right;
  }
  .center {
    text-align: center;
  }
---

<!-- _class: lead invert -->
<!-- _paginate: false -->

# WhiteboxTools + Python による<br>DEMからの流域分割

流出解析のための流域界・小流域の設定手順と注意点

---

# 要点

- **流出点を自分で置いて `watershed` で分割**
  - 観測所・ダム・合流点がそのまま小流域の出口になる
  - 流出モデルのネットワークを組みやすい
- **DEMは河川中心線を焼き込み（`fill_burn`）、窪地は breach で処理**
  - `breach_depressions_least_cost` を使うと、盛土で流れが途切れにくい
- **合流点では3点置き、上流面積を公称値と照合**
  - 本川・支川の2〜3セル上流と、合流点の下流

対象：日本の5mメッシュDEM（手順は解像度・国によらず共通）

---

<!-- _class: invert -->
![bg right:38% fit](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig01_workflow.svg)

# 処理の流れ

<style scoped>section { font-size: 24px; }</style>

1. DEMの前処理（GDAL）
2. 河道の焼き込み `fill_burn`
3. 窪地処理 `breach_depressions_least_cost`
4. 流向・集水量 `d8_pointer` / `d8_flow_accumulation`
5. 河道の抽出 `extract_streams`
6. 流出点の配置とスナップ `jenson_snap_pour_points`
7. 流域分割 `watershed` → ポリゴン化
8. 検証（上流面積・ネットワーク）

2〜7章は1本のスクリプトにまとめて実行できる

---

# 準備データと環境

<style scoped>section { font-size: 22px; } table { font-size: 19px; }</style>

| データ | 用途 | 日本での例 | 海外・全球での例 |
|---|---|---|---|
| DEM | 流向・流域の計算 | 基盤地図情報 5m / 10m | USGS 3DEP、Copernicus GLO-30 |
| 河川中心線 | 焼き込み・照合 | 国土数値情報「河川」 | NHD、OSM、HydroRIVERS |
| 流出点 | 小流域の出口 | 自作 | 自作 |
| 検証用面積 | 上流面積の照合 | 水文水質DB、ダム諸元 | GRDC 観測所情報 |
| 検証用流域界 | 形状の照合 | 国土数値情報「流域界」 | HydroBASINS |

```sh
conda create -n wbt -c conda-forge python=3.11 whitebox gdal rasterio geopandas
```

- 市街地は下水道排水区が集水範囲を決める → DEMだけでは決まらない
- WhiteboxTools 本体は初回実行時にダウンロードされる

---

# DEMの前処理と河道の焼き込み

<style scoped>section { font-size: 23px; }</style>

**前処理（GDAL）**
- JPGIS(XML) → GeoTIFF、5mの欠測区画を10mで補完（`gdalbuildvrt` は後指定が上）
- 投影座標系（JGD2011 平面直角）・正方セル・NoData設定・一回り広く切出し
- **`PREDICTOR=3` は WhiteboxTools で読めない** → `PREDICTOR=1` か無圧縮

**焼き込み（初期段階では省略可）**
- 低平地・盛土・堤防・暗渠で流向が狂う区間に河川中心線を掘り込む
- 用水路・放水路は消す（隣の流域とつながる）
- 位置精度の低い河川データは谷の横に人工の溝を作る
- 焼き込みなしで一度抽出し、**ずれた区間だけ焼き込む**のが改変最小
- ベクタは Shapefile のみ、属性名は英数字10文字以内

---

# 窪地処理：fill ではなく breach

<style scoped>section { font-size: 22px; } pre { font-size: 16px; }</style>

![w:780](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig02_fill_breach.svg)

- fill：盛土上流に平坦面 → 流向が不自然
- breach：盛土を切って通水 → カルバートに近く、改変セルも少ない（Lindsay, 2016）

```python
wbt.breach_depressions_least_cost("dem_burn.tif", "dem_hyd.tif",
    dist=100, max_cost=None, min_dist=True, fill=True)
```

- `dist`：20〜100セルから。`max_cost` 未設定だと鞍部を切り抜く恐れ
- 処理前後の差分で改変量（セル数・最大深さ・改変率）を確認

---

# 流向・集水量と河道の抽出

<style scoped>section { font-size: 22px; } pre { font-size: 16px; }</style>

![w:700](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig04_flowacc_streams.svg)

```python
wbt.d8_pointer("dem_hyd.tif", "d8.tif")
wbt.d8_flow_accumulation("d8.tif", "fac.tif", out_type="cells", pntr=True)
wbt.extract_streams("fac.tif", "streams.tif", threshold=20000)
```

- 閾値はセル数：5m・0.5 km² → $0.5\times10^6/25 = 20{,}000$ セル
- 流向0のセルが流域内部に塊で残る → `dist` 不足か `fill=False`
- `esri_pntr` の設定は後続ツールとそろえる

---

<!-- _class: invert -->
![bg right:45% fit](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig05_outlet_confluence.svg)

# 流出点の配置

<style scoped>section { font-size: 21px; } table { font-size: 17px; }</style>

**合流点では3点**
- 本川 P1・支川 P2：合流点セルの2〜3セル以上上流
- P3：合流点の下流（残流域になる）

**その他**
- 観測所・ダム：公称面積と照合。ダムは堤体直上流
- 中間点：小流域を目標面積の0.5〜2倍に
- 最下流端：河口から少し上流に必ず1点

| ツール | 移動先 | 合流点付近 |
|---|---|---|
| `jenson_snap_pour_points` | 最寄りの河道セル | ○ |
| `snap_pour_points` | 集水量最大セル | ×（本川へ） |

スナップ距離は20〜50m

---

# 流域分割：watershed と subbasins

<style scoped>section { font-size: 20px; } table { font-size: 17px; }</style>

![w:560](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig07_watershed_vs_subbasins.svg)

| | `watershed`（流出点） | `subbasins`（合流点ごと自動） |
|---|---|---|
| 出口 | 自分で決める | 全合流点 |
| 細かさの調整 | 流出点の数・位置 | 河道抽出の閾値のみ |
| 面積のばらつき | そろえられる | 大きい（極小流域が出る） |
| 向く用途 | 集中型モデル、観測所検証 | 分布型モデル、流出点の下見 |

合流点付近の不自然な形状は `ws.tif` をGISで直接修正

---

<!-- _class: invert -->
![bg right:42% fit](https://computational-sediment-hyd.github.io/watershed_whitebox_memo/blog/images/fig08_network.svg)

# 検証

<style scoped>section { font-size: 22px; }</style>

各流出点の上流面積と下流の接続先を出して照合

| 項目 | 目安・確認内容 |
|---|---|
| 上流面積 | 公称値との相対誤差：主要地点で数%以内 |
| ネットワーク | 支川が本川の点を飛ばしていないか |
| 残流域面積 | 負や極端に小さい値がないか |
| 流域界形状 | 面積不一致率、Hausdorff 距離 |
| 河道位置 | 河川データとの平均距離 |

面積が大きく不足 → 盛土で流向が途切れている → カルバートを焼き込む

---

# つまずいたところ

<style scoped>section { font-size: 22px; }</style>

- **本体のダウンロードが途中で切れる**（`IncompleteRead`）
  - zipを手動取得し `site-packages\whitebox\WBT\` に展開、または `set_whitebox_dir()`
- **`PREDICTOR=3` のGeoTIFFが読めない**
  - `gdal_translate -co PREDICTOR=1` で保存し直す
- **作業フォルダ**
  - `set_working_dir()` は絶対パスで。rasterio / geopandas には適用されない
- **最下流端の流域が出ない** — 次を順に確認
  - NoData・DEM端にない（流向0）／他の点と同一セルでない／河道セル上にある
  - 上流の点の直下でない／DEMと座標系が一致
  - 各点の標高・流向・集水量・`ws` 値を読み出して判定
