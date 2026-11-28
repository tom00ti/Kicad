# DOD Envelope Filter 440（＋Voice / Bass MOD）3Dプリント用データ＆造形ガイド

本フォルダ（`case/3d_print/`）には、FDM（熱溶解積層）および光造形 3D プリンター（Bambu Lab / Prusa / Creality / Anycubic 等）でそのままスライス・造形できるよう、**サポート材を最小限（内部サポート完全不要）にする造形向き（`Z = 0` ベッド接地済み）** に配置した高解像度 **3MF / STL / STEP** データを収録しています。

---

## 1. 収録ファイル一覧（`case/3d_print/`）

### ① 本体＋裏蓋 一括プリントプレート（推奨：1回のプリントで両方造形）
総フットプリント **`157.0 mm × 117.0 mm × 高さ 38.0 mm`** のため、**180×180 mm 以上**（Bambu Lab A1 mini / A1 / P1S / X1C、Prusa MINI / MK4、Ender-3 等）のビルドプレートにそのまま収まります。
- **[DOD440_Case_FullSet_PrintPlate.3mf](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_FullSet_PrintPlate.3mf)**（Bambu Studio / OrcaSlicer / PrusaSlicer / Cura 推奨）
- **[DOD440_Case_FullSet_PrintPlate.stl](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_FullSet_PrintPlate.stl)**（高精細 STL メッシュ）
- **[DOD440_Case_FullSet_PrintPlate.step](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_FullSet_PrintPlate.step)**（STEP 形式）
- **[DOD440_Case_FullSet_PrintPlate.f3d](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_FullSet_PrintPlate.f3d)**（Fusion 360 プリント配置プロジェクト）

### ② 個別パーツファイル（本体と裏蓋を別々の色・素材でプリントする場合）
それぞれ原点 $(0, 0, 0)$ 中央・ベッド面 $Z = 0\text{ mm}$ に接地済みです。
- **ケース本体（天面を下にしてベッド接地・開口部上向き）**：
  - **[DOD440_Case_Body_PrintReady.3mf](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_Body_PrintReady.3mf)**
  - **[DOD440_Case_Body_PrintReady.stl](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_Body_PrintReady.stl)**
- **裏蓋（外底面を下にしてベッド接地・インロー段差上向き・M3皿/鍋ネジ座ぐり付き）**：
  - **[DOD440_Case_Lid_PrintReady.3mf](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_Lid_PrintReady.3mf)**
  - **[DOD440_Case_Lid_PrintReady.stl](file:///d:/Kicad/hello_kicad/case/3d_print/DOD440_Case_Lid_PrintReady.stl)**
- **プリント配置プレビュー画像**：
  - **[PrintPlate_Preview.png](file:///d:/Kicad/hello_kicad/case/3d_print/PrintPlate_Preview.png)**

---

## 2. 3D プリント専用に盛り込んだ設計仕様

1. **内部サポート完全不要の向き（Upside-Down Orientation）**：
   - ケース本体は**天面パネルを下（$Z = 0$）**にして配置しています。内部キャビティ（`112 × 68 × 35 mm`）にオーバーハング天井が発生しないため、**内部サポート材ゼロ**で綺麗にプリントでき、天面パネルにビルドプレート（テクスチャード PEI 等）の美しい表面仕上げが転写されます。
2. **裏蓋の位置決めインローリブ（Alignment Lip）**：
   - 裏蓋の内側に **高さ `1.5 mm`・クリアランス `0.3 mm`** のインロー（はめ合い段差）を設けており、4隅のボスを避けてケース開口部にピタッと位置決めされます。
3. **M3 ビス頭収納用の座ぐり穴（Counterbore）**：
   - 裏蓋底面の 4 隅に **$\varnothing 6.5\text{ mm} \times \text{深さ } 2.0\text{ mm}$** の座ぐりを設けており、M3 なべ小ネジ／キャップボルト（長さ `10 mm 〜 12 mm`）の頭が裏蓋表面から飛び出さずフラットに収まります。
   - ケース本体側の 4 隅ボス穴は **$\varnothing 3.2\text{ mm}$（深さ `30 mm`）** です。**M3 タッピングネジ（または M3 小ネジ直ねじ込み）** がそのまま効くほか、入り口を $\varnothing 4.0\text{ mm}$ ドリルで軽く広げて **M3 ヒートセットインサートナット** を熱圧入することも可能です。

---

## 3. 推奨スライサー設定（FDM プリンター）

| 設定項目 | 推奨値 | 理由・ポイント |
| :--- | :--- | :--- |
| **推奨フィラメント素材** | **PETG / PLA+ (PLA Tough) / ABS / ASA** | フットスイッチを踏む踏力に耐えるため、粘りのある PETG または PLA+（メタリックグリーン等）が最適です。 |
| **積層ピッチ（Layer Height）** | **`0.20 mm`**（0.4mm ノズル時） | 寸法精度と造形時間のバランスが最も良好です。 |
| **壁ループ数（Wall Loops / Perimeters）** | **`4 〜 5 周`**（約 `1.6 〜 2.0 mm`） | 側壁（`2.5 mm`）とネジボス周りの強度・タッピング保持力を高めるため 4 周以上を推奨します。 |
| **トップ／ボトムレイヤー数** | **`5 〜 6 層`**（約 `1.0 〜 1.2 mm`） | 天面パネル（厚み `3.0 mm`）の剛性をしっかり確保します。 |
| **インフィル密度・パターン** | **`25% 〜 40%`（ジャイロイド / グリッド）** | ペダル筐体として踏んでもたわまない剛性が得られます。 |
| **サポート材（Support）** | **原則 OFF（または側面ジャック穴のみツリーサポート ON）** | 内部キャビティはサポート不要です。側面の丸穴（$\varnothing 9.8\text{ mm}$ / $\varnothing 12.0\text{ mm}$）は多くの FDM 機でブリッジ造形可能ですが、穴上部の垂れを防ぎたい場合のみ「ビルドプレートからのみ（ツリーサポート）」を有効にしてください。 |
| **ノイズシールド対策（実用時）** | **内面に導電性銅箔テープを貼付** | 樹脂製ケースはアルミケースと異なり電磁シールド性がないため、内壁と裏蓋内面に**導電性粘着銅箔テープ（100円ショップやAmazon等で入手可）**を貼り、ジャックの GND（スリーブ）と導通させると外来ノイズを完璧に遮断できます。 |

