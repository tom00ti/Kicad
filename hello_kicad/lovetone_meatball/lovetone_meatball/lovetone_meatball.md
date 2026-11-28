# Lovetone Meatball 回路自作・KiCad PCB 設計仕様書

1990年代に英国 Lovetone 社（Dan Coggins & Vlad Naslas）が開発した伝説的エンベロープ・フィルター「Lovetone Meatball」をクローン製作・KiCad 設計するための総合技術仕様書です。

---

## 1. 回路概要と特徴

Meatball は Mu-Tron III をベースに大幅な拡張と再設計が施された、**アナログ・フィルターペダルの最高峰**です。Radiohead（コリン・グリーンウッド）、The Edge（U2）、Kevin Shields（My Bloody Valentine）らが愛用したことで知られ、オリジナル実機は中古市場で25万〜35万円超で取引されています。

```
[Input] ──> [入力バッファ] ─┬──> [FX Loop Send] ──(外部エフェクト)──> [FX Loop Return] ──┐
                            │                                                              │
                            ├──> [エンベロープ検波段] (全波整流 + Attack/Decay積分)        │
                            │           │                                                  │
                            │           ▼                                                  ▼
                            │      [LED ドライバ] ──(光結合)──> [LDR × 4] ──> [SVF フィルターコア]
                            │                                                       │
                            └─────────────────────> [Blend 回路] <──────────────────┘
                                                        │
                                                        ▼
                                                     [Output]
```

### 核心的な機能
1. **ステート・バリアブル・フィルター（SVF）**:
   * Low Pass（LP）、Band Pass（BP）、High Pass（HP）、およびフィルターバイパスを自在に切り替え可能。
2. **完全独立のアタック＆ディケイ制御**:
   * 音の立ち上がり（ピッキング時の開き速度）と減衰（閉じる速度）を個別のポットで極限まで追い込めます。
3. **独立オンボード FX ループ（Send / Return）**:
   * フィルター回路の内部（エンベロープ検出前、またはフィルター通過直前）に歪みペダルやディレイをインサート可能。
   * 「原音のピッキングダイナミクスで、ファズで歪ませた音をフィルターする」といった通常のペダル配置では不可能な挙動を実現します。
4. **4つの周波数帯域セレクター（Band）**:
   * ギターの超高域からベースの重低音、シンセサイザーのサブベース帯域まで対応。

---

## 2. コントロール体系とスイッチ仕様

Meatball は **6つのポット** と **4つのスイッチ（オリジナルはロータリースイッチ）** で構成されます。

### 2.1 ポテンショメータ（6 ノブ）
* **Sensitivity（または Intensity）**: ピッキングに対するエンベロープ検出の感度調整。
* **Attack**: フィルターが開くまでの反応速度（速い〜極端に遅いスウィープ）。
* **Decay**: フィルターが閉じるまでのリリース時間。
* **Resonance**: フィルターの尖り度合い（Q 値）。最大付近で自己発振（自己レゾナンス）します。
* **Color**: レゾナンスの帯域特性・キャラクターの微調整。
* **Blend**: 原音（Dry / Clean）とフィルター通過音（Wet）の無段階ミックス。

### 2.2 ロータリースイッチ / 切り替えスイッチ（4系統）
* **Filter Type（4ポジション ロータリー）**:
  1. Low Pass (LP)
  2. Band Pass (BP)
  3. High Pass (HP)
  4. Off（フィルターバイパス / FX ループのみ有効）
* **Band / Frequency Range（4ポジション ロータリー）**:
  1. Lowest（極低域：ベース・シンセベース用）
  2. Low-Mid
  3. High-Mid
  4. High（高域：カッティングギター用）
* **Sweep Direction / Mode（2〜4ポジション）**:
  * Up（ピッキングで高域へ開く） / Down（ピッキングで低域へ沈む）の切り替え。
* **Trigger Source / FX Loop Mode**:
  * 内部シグナルトリガー / 外部ループトリガーのルーティング切り替え。

---

## 3. 部品表（BOM / Bill of Materials）

※代表的な DIY クローン（MusicPCB Meat Sphere / Aion FX Spectron 等）に準拠した定数です。

### 3.1 半導体・IC・ダイオード
| リファレンス例 | 型番 / 仕様 | 数量 | 役割・選定基準 |
| :--- | :--- | :---: | :--- |
| **IC1, IC2, IC3** | **TL074** (Quad Op-Amp) | 3 | 低雑音 JFET クアッドオペアンプ（または TL072 × 6 で構成） |
| **IC4** | **LM324** または **TL072** | 1 | エンベロープ検波・比較回路用 |
| **Q1, Q2, Q3** | **2N3904** (NPN) | 3〜4 | LED ドライバ、スイッチング用汎用トランジスタ |
| **Q4** | **2N3906** (PNP) | 1〜2 | 電源・制御用汎用トランジスタ |
| **D1 〜 D8** | **1N4148** | 8 | 高速スイッチングダイオード（整流・検波回路） |
| **D_PWR** | **1N5817** | 1 | 電源逆接保護用ショットキーダイオード |

### 3.2 光学素子（オプトカプラ / LED + LDR）
Meatball のトーンと追従性を決める最も重要なパーツです。**4基の LDR** を使用します。

| 素子 | 推奨型番 | 数量 | 選定・製作ノウハウ |
| :--- | :--- | :---: | :--- |
| **LED** | **5mm 緑色拡散LED (Green Diffused)** | 2〜4 | ※**高輝度タイプは不可**。標準輝度（約20〜50mcd）の拡散緑色LEDが最も LDR の感度曲線に合致します。 |
| **LDR (CdS)** | **GL5516** または **GL5528** | 4 | 明抵抗: $10\text{k}\Omega \sim 30\text{k}\Omega$ / 暗抵抗: $1\text{M}\Omega \sim 2\text{M}\Omega$ 程度。 |
| *(市販代替)* | **VTL5C3** (Vactrol) | 4 | オリジナル系ビルダー定番。ただし高価（4個で約8,000円）なため自作オプトカプラ推奨。 |

### 3.3 ポテンショメータ＆スイッチ
* **POT1 (Sensitivity)**: `100kΩ Linear (B100k)`
* **POT2 (Attack)**: `5kΩ Linear (B5k)` または `10kΩ Reverse Log (C10k)`
* **POT3 (Decay)**: `100kΩ Log (A100k)`
* **POT4 (Resonance)**: `100kΩ Linear (B100k)`
* **POT5 (Color)**: `50kΩ Linear (B50k)`
* **POT6 (Blend)**: `100kΩ Linear (B100k)`
* **Rotary Switches**:
  * 3P4T または 2P4T / 1P4T ロータリースイッチ（Lorlin 製 CK1049 または Alpha 16mm ミニロータリー）× 2〜4基
  * *(MOD)*: Sweep や Mode は 2 回路 2 接点のトグルスイッチ（DPDT / SPDT）に置き換え可能。

### 3.4 主要受動素子（抜粋）
* **抵抗**: 1/4W 金属皮膜 1%（約50〜60本）
* **フィルムコンデンサ**:
  * フィルター帯域決定用: `1nF`, `10nF`, `47nF`, `100nF`, `220nF` 等（誤差 5% 以下の高品質フィルム推奨）
* **電解コンデンサ**:
  * 電源平滑およびカップリング用: `1µF`, `10µF`, `47µF`, `100µF`（耐圧 25V 以上）

---

## 4. 自作オプトカプラ（LED + LDR）の製作・遮光テクニック

市販の Vactrol（VTL5C3 等）が高騰しているため、**LED と CdS セルを熱収縮チューブで一体化する DIY 方式** が世界の標準です。

```
       ┌─────────────────────────────────────┐
──(+)─-┤ 5mm 拡散緑色 LED                    │
──(-)─-┤                                     │ <── 黒色熱収縮チューブ (内径6〜8mm)
       │  [光照射]                           │     ※内側にアルミ箔を巻くと遮光・反射率UP
       │                                     │
──[1]──┤ LDR (CdS 光導電セル: GL5516)        │
──[2]──┤                                     │
       └─────────────────────────────────────┘
```

1. **ペアリング選定**:
   * 4つの LDR（CdS）はテスターで明抵抗・暗抵抗を測定し、**抵抗値特性が近いもの同士を2ペア選別**します。
2. **組み立て手順**:
   * LED のレンズ先端と LDR の受光面を 1〜2mm の距離で向かい合わせにします。
   * 内側に小さなアルミテープ（光を内部反射させて効率を上げる）を巻き、その上から**黒色の肉厚熱収縮チューブ**を被せてヒートガン等で収縮させます。
   * チューブの両端（足が出ている根元）から外光が入らないよう、黒色の液体ゴム（Liquid Tape）や黒エポキシ樹脂で封止（遮光）します。

---

## 5. KiCad 基板設計の重要ルール（Aion FX Spectron v1.2 準拠・1590XX 最終組図＆5基板＋7オフボードジャック構成）

本プロジェクトの回路図（`lovetone_meatball.kicad_sch`）およびパターン図（`lovetone_meatball.kicad_pcb`）は、Aion FX Spectron v1.2 ドキュメント（Page 1 基板構成・Page 13 回路図・Page 16 `ENCLOSURE LAYOUT`・Page 17 `WIRING DIAGRAM`）の**最終組図（`1590XX` 筐体内の5基板モジュール＋天面7オフボードジャック実装・配線）**を忠実に再現して設計されています。

### ① `1590XX` 最終組図の5基板＋天面7オフボードジャック構成
1. **Top-Wall Offboard Enclosure Jacks（筐体天面オフボードジャック 7基: Page 17 `WIRING DIAGRAM`）**
   * `1590XX` 筐体天面（上壁）に左から右へ以下の順序で配置し、メイン基板・バイパス基板の各パッドヘッダと直接結線：
     1. `J17 IN`（Switchcraft 111X モノラルジャック）→ バイパス基板 `J13`（`JACK IN` / `GND`）
     2. `J18 LOOP SEND`（Neutrik NMJ6HC-S ジャック）→ メイン基板 `J3.1 (SND)`、および `J19` のノーマルクローズ接点（`TN`）と連動
     3. `J19 LOOP RETURN`（Neutrik NMJ6HC-S スイッチドジャック）→ メイン基板 `J3.2 (RET)`（未挿抜時は `J18 SEND` が `TN` スイッチ経由でスルー）
     4. `J16 DC`（Lumberg 2.1mm DCジャック）→ バイパス基板 `J13.1 (+V)` およびスターアース（`J13.3` / `J17.S` / `J22.S`）
     5. `J20 DECAY EXPR.`（Neutrik NMJ6HC-S スイッチドジャック）→ メイン基板 `J4 (TIP / SLV)`
     6. `J21 INTENSITY EXPR.`（Neutrik NMJ6HC-S TRSジャック）→ メイン基板 `J5 (TIP / SLV)`
     7. `J22 OUT`（Switchcraft 111X モノラルジャック）→ バイパス基板 `J13.4 (JACK OUT)`
2. **Board 1: メイン基板（Main Board: `5.48" × 2.03"` = `139.2 mm × 51.6 mm`）**
   * **上辺**: 16mm ライトアングル基板直付けポット 6基（`RV2 BLEND`, `RV7 INTENSITY`, `RV1 COLOR`, `RV6 DECAY`, `RV5 ATTACK`, `RV3 SENSITIVITY`）を `0.90"`（`22.86 mm`）ピッチで配置（Page 16 `ENCLOSURE LAYOUT` の通り、Ø16mm 丸型ポット本体と軸中心 `+` マークがメイン基板上辺から上方に張り出す構造）。ポット間にオフボード配線用パッドヘッダ（`J3 LOOP: SND/RET`, `J4 DECAY EXPR.: TIP/SLV`, `J5 INTENSITY EXPR.: TIP/SLV`, `J7 EXT. TRIGGER: GND/SW/TIP`）を配置。
   * **左右アーチ型（半円）カットアウト**: 左右のロータリースイッチ・ドーターボード（`RANGE`, `SWEEP`）が最終組図姿勢で収まる**半円アーチ型切り欠き**を設け、左カットアウト直下に水平10ピンヘッダ（`J8: 1..10`）と8本の縦置き帯域キャパシタ列（`C15, C16, C17, C14, C10, C11, C12, C13`）＋バイアス分圧抵抗（`R21, R20`）、右カットアウト直下に水平5ピンヘッダ（`J10: 1..5`）を配置。
   * **中央部**: 3基のトグルスイッチ（`SW3 MODE`, `SW1 FILTER`, `SW2 BANDWIDTH`）と3基の DIP-8 オペアンプ（`IC3 TL072P`, `IC1 TL072P`, `IC2 LM358N`）、2組のディスクリート光結合ペア（`R_LDR1 + D6`, `R_LDR2 + D7`）、および Spectron v1.2 仕様のエンベロープ検波バイアス調整トリマ（`RV4 BIAS 100k` + `R23 22k`）・`COLOR` ポット 2–3番ピンジャンパを実装。
   * **下辺**: バイパス基板の `J12`・`J14` と垂直方向に対向整列する左右2組の3ピンヘッダ（左 `J1: +V / GND / IN`、右 `J2: OUT / SN.A / SN.B`）を配置。
3. **Board 2: RANGE ロータリー・ドーターボード（`1.05" × 1.23"` = `26.7 mm × 31.2 mm`、最終組図の正立姿勢）**
   * メイン基板左側の半円アーチ型カットアウト内に配置。上辺がロータリースイッチ外周に沿った半円アーチ形状、下辺がフラット形状となり、下辺の水平10ピンヘッダ（`J9: 1..10`）がメイン基板の `J8`（`1..10`）の真上に対向整列して直結。
4. **Board 3: SWEEP ロータリー・ドーターボード（`1.05" × 1.23"` = `26.7 mm × 31.2 mm`、最終組図の正立姿勢）**
   * メイン基板右側の半円アーチ型カットアウト内に配置。上辺が半円アーチ形状、下辺がフラット形状となり、下辺の水平5ピンヘッダ（`J11: 1..5`）がメイン基板の `J10`（`1..5`）の真上に対向整列して直結。
5. **Board 4: バイパス / フットスイッチ基板（Bypass Board: `2.18" × 0.95"` = `55.4 mm × 24.1 mm`）**
   * メイン基板中央下部に配置。上辺の左3ピン（`J12: +V / GND / PCB_IN`）と右3ピン（`J14: PCB_OUT / SN.A / SN.B`）がメイン基板の `J1`・`J2` の真下に整列し、中央4ピン（`J13: +V / J.IN / GND / J.OUT`）が天面 `DC` / `IN` / `OUT` ジャックと結線。左列に `D1 (1N5817)`・`D8 (SENSE 5mm Green LED)`・`C20 (100n)`、中央に `SW6 (3PDT Stomp Switch)`、右列に `R22 (330R)`・`D9 (LED 5mm Red)`・`R25 (LEDR 10k)` を実装。
6. **Board 5: EXT. TRIGGER サブ基板（`NMJ6` Sub-PCB）**
   * `1590XX` 筐体右下隅に配置。基板実装型 1/4" ジャック `J6 (Neutrik NMJ6HCD2)` のスリーブ・ナット部が `1590XX` 筐体右壁から外へ突出し、左側の面取りタブ上の3ピンヘッダ（`J15: TIP / SW / GND`）からメイン基板右上の `J7` へ3本ハーネスで結線。

### ② Page 15 `DRILL TEMPLATE` 完全準拠の `1590XX` ケース外形・穴あけ座標一覧
* **基準原点 `CENTER (0, 0)`**: KiCad 基板座標 **`(CX, CY) = (148.50 mm, 96.50 mm)`**
* **`1590XX` エンクロージャー外寸**: **`5.72" × 4.77"`（`145.30 mm × 121.16 mm`）** → `X = 75.85 .. 221.15 mm`, `Y = 35.92 .. 157.08 mm`

| 対象パーツ / 穴名称 | Page 15 ドリル座標 (`x, y` [inch]) | 中心からの距離 (`dx, dy` [mm]) | KiCad 配置・穴中心座標 `(X, Y)` [mm] | 指定ドリル径 |
| :--- | :---: | :---: | :---: | :---: |
| **`J17 IN` (天面)** | `x = +2.14"` (内面左 `-2.14"`) | `(-54.4, -55.3)` | `(94.10, 41.20)` | `ø3/8"` (`9.5 mm`) |
| **`J18 LOOP SEND` (天面)** | `x = +1.47"` (内面左 `-1.47"`) | `(-37.4, -55.3)` | `(111.10, 41.20)` | `ø7/16"` (`11.1 mm`) |
| **`J19 LOOP RETURN` (天面)** | `x = +0.715"` (内面左 `-0.715"`) | `(-18.2, -55.3)` | `(130.30, 41.20)` | `ø7/16"` (`11.1 mm`) |
| **`J16 DC` (天面中央)** | `x = 0` | `(0.0, -56.0)` | `(148.50, 40.50)` | `ø1/2"` (`12.7 mm`) |
| **`J20 DECAY EXPR.` (天面)** | `x = -0.715"` (内面右 `+0.715"`) | `(+18.2, -55.3)` | `(166.70, 41.20)` | `ø7/16"` (`11.1 mm`) |
| **`J21 INTENSITY EXPR.` (天面)** | `x = -1.47"` (内面右 `+1.47"`) | `(+37.4, -55.3)` | `(185.90, 41.20)` | `ø7/16"` (`11.1 mm`) |
| **`J22 OUT` (天面)** | `x = -2.14"` (内面右 `+2.14"`) | `(+54.4, -55.3)` | `(202.90, 41.20)` | `ø3/8"` (`9.5 mm`) |
| **`RV2 BLEND` (ポット軸)** | `x = +2.25", y = +1.58"` | `(-57.15, -40.13)` | 軸 `(91.35, 56.37)` / 端子 `(91.35, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`RV7 INTENSITY` (ポット軸)** | `x = +1.35", y = +1.58"` | `(-34.29, -40.13)` | 軸 `(114.21, 56.37)` / 端子 `(114.21, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`RV1 COLOR` (ポット軸)** | `x = +0.45", y = +1.58"` | `(-11.43, -40.13)` | 軸 `(137.07, 56.37)` / 端子 `(137.07, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`RV6 DECAY` (ポット軸)** | `x = -0.45", y = +1.58"` | `(+11.43, -40.13)` | 軸 `(159.93, 56.37)` / 端子 `(159.93, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`RV5 ATTACK` (ポット軸)** | `x = -1.35", y = +1.58"` | `(+34.29, -40.13)` | 軸 `(182.79, 56.37)` / 端子 `(182.79, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`RV3 SENSITIVITY` (ポット軸)** | `x = -2.25", y = +1.58"` | `(+57.15, -40.13)` | 軸 `(205.65, 56.37)` / 端子 `(205.65, 68.90)` | `ø9/32"` (`7.1 mm`) |
| **`SW4 RANGE` (3P4T ロータリー)** | `x = +2.10", y = +0.18"` | `(-53.34, -4.57)` | `(95.16, 91.93)`（回り止め穴 `(103.42, 87.15)`） | `ø3/8"` + `ø1/8"` |
| **`SW3 MODE` (DPDT トグル)** | `x = +1.05", y = +0.18"` | `(-26.67, -4.57)` | `(121.83, 91.93)` | `ø1/4"` (`6.35 mm`) |
| **`SW1 FILTER` (SPDT トグル)** | `x = 0, y = +0.18"` | `(0.00, -4.57)` | `(148.50, 91.93)` | `ø1/4"` (`6.35 mm`) |
| **`SW2 BANDWIDTH` (SPDT トグル)** | `x = -1.05", y = +0.18"` | `(+26.67, -4.57)` | `(175.17, 91.93)` | `ø1/4"` (`6.35 mm`) |
| **`SW5 SWEEP` (3P4T ロータリー)** | `x = -2.10", y = +0.18"` | `(+53.34, -4.57)` | `(201.84, 91.93)`（回り止め穴 `(209.97, 87.15)`） | `ø3/8"` + `ø1/8"` |
| **`D8 SENSE LED`** | `x = +0.775", y = -1.58"` | `(-19.69, +40.13)` | `(128.82, 136.63)` | `ø5/16"` (`7.9 mm`) |
| **`SW6 BYPASS` (3PDT)** | `x = 0, y = -1.58"` | `(0.00, +40.13)` | `(148.50, 136.63)` | `ø15/32"` (`11.9 mm`) |
| **`D9 BYPASS LED`** | `x = -0.775", y = -1.58"` | `(+19.69, +40.13)` | `(168.18, 136.63)` | `ø5/16"` (`7.9 mm`) |
| **`J6 EXT. TRIGGER` (右側面)** | `y = -1.49"` (`37.9 mm` below center) | `(+61.00, +37.85)` | `(209.50, 134.35)` | `ø7/16"` (`11.1 mm`) |

### ③ 極太パターン（0.60〜1.00 mm）・全面ベタGND（B.Cu / F.Cu 2層＋18箇所GNDステッチングビア）・完全直接結線（0ラベル）と DRC / ERC 完全クリア
* **回路図（`lovetone_meatball.kicad_sch`）**: A2図面上に5基板＋天面7オフボードジャックの全94コンポーネント（100シンボルユニット＋34電源シンボル）・64ネットを配置し、基板間ハーネス（`J1↔J12`, `J2↔J14`, `J8↔J9`, `J10↔J11`, `J7↔J15`）およびオフボードジャック配線まで含めて**ラベル数 0（完全直接結線 624セグメント）・ERC違反 0**で設計。
* **パターン図（`lovetone_meatball.kicad_pcb`）**:
  * **極太銅箔パターン**: 電源・GND幹線を **`1.00 mm`（一部 `0.80 mm`）**、一般信号ラインを **`0.60 mm`（狭ピッチ部 `0.50 mm`）** に大幅拡幅。
  * **大型ビア＆GNDステッチングビア**: 信号ビアを **`0.70 mm / ドリル 0.38 mm`** に拡大するとともに、メイン基板・ドーターボード・バイパス基板・トリガー基板の計18箇所に **`0.80 mm / ドリル 0.40 mm` の GND ステッチングビア** を追加し、表裏の GND 電位を強固に一体化。
  * **全面ソリッドベタGND（`B.Cu` / `F.Cu` 両面）**: `0.80 mm` 幅のオーバーラップ銅箔メッシュ＆ベタラインを `0.50 mm` グリッドで `B.Cu`・`F.Cu` 両面に隙間なく敷き詰め、孤立島ゼロ（BFS連結検証済み）・**DRC違反 0・未結線 0・コートヤード重複 0**を達成。

---

## 6. Fusion 360 3Dエンクロージャー設計（Page 15 `DRILL TEMPLATE` ＆ Hammond `1590XX` / タカチ `TD12-15-4N` 準拠）

Aion FX Spectron ドキュメント **Page 15 `DRILL TEMPLATE`** の実寸ドリル座標および **Hammond `1590XX` / タカチ電機工業（Takachi）`TD12-15-4N` アルミダイキャストケース規格**に完全準拠した3D CADモデルを **Fusion 360** で作成し、[`case/`](file:///d:/Kicad/lovetone_meatball/case) ディレクトリに格納しています。

### 6.1 3D CAD 出力ファイル一覧（[`case/`](file:///d:/Kicad/lovetone_meatball/case) フォルダ）
* **アセンブリ（ケース本体＋ボトム蓋 2ボディ統合）**:
  * **Fusion 360 ネイティブアーカイブ**: [`case/Enclosure_1590XX_Takachi.f3d`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi.f3d)
  * **STEP アセンブリファイル（本体＋裏蓋）**: [`case/Enclosure_1590XX_Takachi_With_Lid.step`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi_With_Lid.step)
* **ケース本体単体（`Enclosure_1590XX_Takachi`）**:
  * **STEP ファイル**: [`case/Enclosure_1590XX_Takachi.step`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi.step)
  * **STL ファイル**: [`case/Enclosure_1590XX_Takachi.stl`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi.stl)
* **ボトム蓋単体（`Bottom_Lid_1590XX_Takachi`）**:
  * **STEP ファイル**: [`case/Bottom_Lid_1590XX_Takachi.step`](file:///d:/Kicad/lovetone_meatball/case/Bottom_Lid_1590XX_Takachi.step)
  * **STL ファイル**: [`case/Bottom_Lid_1590XX_Takachi.stl`](file:///d:/Kicad/lovetone_meatball/case/Bottom_Lid_1590XX_Takachi.stl)
* **Page 15 ドリルテンプレート参照図**: [`case/Spectron_Page15_Drill_Template.png`](file:///d:/Kicad/lovetone_meatball/case/Spectron_Page15_Drill_Template.png)
* **レンダリング確認画像**:
  * 北西アイソメトリック視（天面16穴＋奥面7穴＋左側面1穴を同時確認）: [`case/Enclosure_1590XX_Takachi_iso_nw.png`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi_iso_nw.png)
  * 天面正面視（全16穴配置）: [`case/Enclosure_1590XX_Takachi_top.png`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi_top.png)
  * 裏面キャビティ視（内部中空構造＋4隅ビスボス `M3.5` 下穴）: [`case/Enclosure_1590XX_Takachi_bottom_cavity.png`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi_bottom_cavity.png)
  * ボトム蓋 内面アイソメ視（インロー嵌合リブ＋4隅ボス逃がし形状）: [`case/Bottom_Lid_1590XX_Takachi_inner_iso.png`](file:///d:/Kicad/lovetone_meatball/case/Bottom_Lid_1590XX_Takachi_inner_iso.png)
  * ボトム蓋 外面アイソメ視（4隅 `M3.5` 90°皿モミ穴形状）: [`case/Bottom_Lid_1590XX_Takachi_outer_iso.png`](file:///d:/Kicad/lovetone_meatball/case/Bottom_Lid_1590XX_Takachi_outer_iso.png)
  * ケース本体＋ボトム蓋 装着状態（裏面アイソメ視）: [`case/Enclosure_1590XX_Takachi_with_Lid_bottom.png`](file:///d:/Kicad/lovetone_meatball/case/Enclosure_1590XX_Takachi_with_Lid_bottom.png)

### 6.2 ケース本体 ＆ ボトム蓋の基本寸法（Hammond `1590XX` / タカチ `TD12-15-4N` 準拠）
* **ケース本体外寸（幅 `W` × 奥行 `L` × 高さ `H`）**: **`145.30 mm × 121.20 mm × 35.00 mm`**（`5.72" × 4.77" × 1.38"`）
* **ボトム蓋外寸（幅 `W` × 奥行 `L` × 厚み `T`）**: **`145.30 mm × 121.20 mm × 4.00 mm`**（`Z = -4.00 .. 0.00 mm`、蓋装着時の総高さ **`39.00 mm` = `1.54"`**）
  * **内面インロー嵌合リブ（位置決めステップ）**: 外寸 `139.80 mm × 115.70 mm`（ケース内壁に対して片側 `0.25 mm` クリアランス）、リブ高さ `2.00 mm`（`Z = 0.00 .. +2.00 mm`）、リブ幅 `2.00 mm`、4隅ビスボスとの干渉を避けるコーナー逃がし形状付き。
  * **4隅皿ビス穴**: `X = ±67.50 mm, Y = ±55.50 mm` に貫通穴 **`ø3.80 mm`** ＋ 外面（`Z = -4.00 mm`）側に **皿モミ加工（外径 `ø7.20 mm` × 90°テーパー）** を配置。
* **本体肉厚**: 天面 **`2.50 mm`**、側壁 **`2.50 mm`**（内寸 `140.30 mm × 116.20 mm × 32.50 mm`）
* **コーナーR**: 外周4隅 **`R5.0 mm`**、内周4隅 **`R2.5 mm`**
* **内部4隅ビスボス**: `X = ±67.50 mm, Y = ±55.50 mm`（ボス外径 `ø7.6 mm`、裏蓋ビス用下穴 `ø3.2 mm`）

### 6.3 全24箇所の加工穴仕様（Page 15 `DRILL TEMPLATE` 完全一致）
1. **天面パネル（計16穴）**:
   * **上段ポット穴 × 6箇所（`Y = +1.58"` = `+40.132 mm`、穴径 `ø9/32"` = `7.144 mm`）**:
     `SENSITIVITY` (`-57.15 mm`), `ATTACK` (`-34.29 mm`), `DECAY` (`-11.43 mm`), `COLOR` (`+11.43 mm`), `INTENSITY` (`+34.29 mm`), `BLEND` (`+57.15 mm`)
   * **中段ロータリースイッチ主軸穴 × 2箇所（`Y = +0.18"` = `+4.572 mm`、穴径 `ø3/8"` = `9.525 mm`）**:
     `SWEEP` (`X = -2.10"` = `-53.34 mm`), `RANGE` (`X = +2.10"` = `+53.34 mm`)
   * **中段ロータリー回り止め穴 × 2箇所（`Y = +0.368"` = `+9.347 mm`、穴径 `ø1/8"` = `3.175 mm`）**:
     `SWEEP Index` (`X = -2.42"` = `-61.468 mm`), `RANGE Index` (`X = +1.775"` = `+45.085 mm`)
   * **中段トグルスイッチ穴 × 3箇所（`Y = +0.18"` = `+4.572 mm`、穴径 `ø1/4"` = `6.350 mm`）**:
     `BANDWIDTH` (`X = -1.05"` = `-26.67 mm`), `FILTER` (`X = 0.00 mm`), `MODE` (`X = +1.05"` = `+26.67 mm`)
   * **下段フットスイッチ＆LEDベゼル穴 × 3箇所（`Y = -1.58"` = `-40.132 mm`）**:
     `BYPASS LED` (`X = -0.775"` = `-19.685 mm`, `ø5/16"` = `7.938 mm`), `BYPASS 3PDT` (`X = 0.00 mm`, `ø15/32"` = `11.906 mm`), `SENSE LED` (`X = +0.775"` = `+19.685 mm`, `ø5/16"` = `7.938 mm`)
2. **奥面（North Wall: `Y = +60.60 mm`、計7穴）**:
   * 天面から `10.1 mm`（`0.398"`）下方の `Z = 24.90 mm` ライン上に7基のジャック穴を加工：
     * `OUTPUT` (`X = -2.14"` = `-54.356 mm`, `ø3/8"` = `9.525 mm`)
     * `INTENSITY EXPR.` (`X = -1.47"` = `-37.338 mm`, `ø7/16"` = `11.113 mm`)
     * `DECAY EXPR.` (`X = -0.715"` = `-18.161 mm`, `ø7/16"` = `11.113 mm`)
     * `DC` (`X = 0.00 mm`, 天面から `9.8 mm` 下 `Z = 25.20 mm`, `ø1/2"` = `12.700 mm`)
     * `LOOP RETURN` (`X = +0.715"` = `+18.161 mm`, `ø7/16"` = `11.113 mm`)
     * `LOOP SEND` (`X = +1.47"` = `+37.338 mm`, `ø7/16"` = `11.113 mm`)
     * `INPUT` (`X = +2.14"` = `+54.356 mm`, `ø3/8"` = `9.525 mm`)
3. **左側面（West Wall: `X = -72.65 mm`、計1穴）**:
   * `EXTERNAL TRIGGER` (`Y = -1.49"` = `-37.846 mm`, 底面から `0.46875"` = `11.906 mm` 高さ, `ø7/16"` = `11.113 mm`)
   * ※内部から見て右側面に位置するため、外表面（天面）から見ると左側面手前側に位置します。

---

## 7. 基板メーカー発注用・製造専用データ（[`manufacturing/`](file:///d:/Kicad/lovetone_meatball/manufacturing) フォルダ）

基板メーカー（JLCPCB / PCBWay / Elecrow 等）へそのまま発注できるよう、以下2点の処理を行った**製造専用KiCad基板データ（`.kicad_pcb`）・ガーバー一式（`gerber/`）・発注用ZIPアーカイブ（`*_gerbers.zip`）・確認用PDF（`*.pdf`）・DRC検証レポート（`drc_report.json`）**を [`manufacturing/`](file:///d:/Kicad/lovetone_meatball/manufacturing) ディレクトリに格納しています。

1. **オフボード部品および基板間ハーネス配線の完全除外**:
   * 筐体天面に直付けされる7個のオフボードジャック（`J16 DC`, `J17 IN`, `J18 LOOP SEND`, `J19 LOOP RETURN`, `J20 DECAY EXPR.`, `J21 INTENSITY EXPR.`, `J22 OUT`）を基板データから除外（PCB実装部品 **87点** のみを配置）。
   * 基板間を結ぶワイヤハーネス配線（`J1↔J12`, `J2↔J14`, `J8↔J9`, `J10↔J11`, `J7↔J15`）およびオフボードジャックへの空中配線を銅箔レイヤから完全除外し、**各基板内部で完結する88ネットのみを極太パターン（電源・GND最大 `1.00 mm`、信号最大 `0.60 mm`）＋表裏ソリッドベタGND（`B.Cu` / `F.Cu` 両面 `0.80 mm` グリッド）で配線**。
2. **5枚の基板それぞれの外形線を `Edge.Cuts`（外形カット線）に設定**:
   * ① **5枚一括配置パネル版**（[`manufacturing/panel_5_boards/`](file:///d:/Kicad/lovetone_meatball/manufacturing/panel_5_boards)）と、② **基板ごとの単体発注用フォルダ5種**（`1_main_board` 〜 `5_ext_trigger_board`）の両方を完備。
   * **全6ターゲットすべてにおいて KiCad 10 公式 DRC 検証で「DRC違反: `0` 件」「未結線（Unconnected）: `0` 件」「コートヤード重複: `0` 件」を達成済み**。

### 7.1 製造専用ファイル一覧（[`manufacturing/`](file:///d:/Kicad/lovetone_meatball/manufacturing) フォルダ）

| 区分 | 対象基板 | 外形寸法 (`Edge.Cuts`) | 実装部品数 | 発注用ガーバーZIP | KiCad PCB / 確認用PDF / DRCレポート |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **一括** | **5枚全基板配置データ**<br>(`panel_5_boards`) | 全5枚の外形線を `Edge.Cuts` 化 | 87点 | [`Spectron_5Boards_Panel_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/panel_5_boards/Spectron_5Boards_Panel_gerbers.zip) | • [`Spectron_5Boards_Panel.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/panel_5_boards/Spectron_5Boards_Panel.kicad_pcb)<br>• [`Spectron_5Boards_Panel.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/panel_5_boards/Spectron_5Boards_Panel.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/panel_5_boards/drc_report.json) (**違反0 / 未結線0**) |
| **単体①** | **メイン基板**<br>(`1_main_board`) | `139.20 × 57.00 mm`<br>(左右アーチ切欠き付) | 71点 | [`Main_Board_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/1_main_board/Main_Board_gerbers.zip) | • [`Main_Board.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/1_main_board/Main_Board.kicad_pcb)<br>• [`Main_Board.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/1_main_board/Main_Board.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/1_main_board/drc_report.json) (**違反0 / 未結線0**) |
| **単体②** | **RANGE ドーター基板**<br>(`2_range_board`) | `27.30 × 31.15 mm`<br>(上辺半円アーチ形状) | 2点<br>(`SW4, J9`) | [`Range_Board_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/2_range_board/Range_Board_gerbers.zip) | • [`Range_Board.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/2_range_board/Range_Board.kicad_pcb)<br>• [`Range_Board.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/2_range_board/Range_Board.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/2_range_board/drc_report.json) (**違反0 / 未結線0**) |
| **単体③** | **SWEEP ドーター基板**<br>(`3_sweep_board`) | `27.30 × 31.15 mm`<br>(上辺半円アーチ形状) | 2点<br>(`SW5, J11`) | [`Sweep_Board_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/3_sweep_board/Sweep_Board_gerbers.zip) | • [`Sweep_Board.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/3_sweep_board/Sweep_Board.kicad_pcb)<br>• [`Sweep_Board.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/3_sweep_board/Sweep_Board.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/3_sweep_board/drc_report.json) (**違反0 / 未結線0**) |
| **単体④** | **バイパス / 3PDT基板**<br>(`4_bypass_board`) | `55.40 × 24.00 mm`<br>(矩形) | 10点<br>(`SW6, D1, D8, D9`他) | [`Bypass_Board_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/4_bypass_board/Bypass_Board_gerbers.zip) | • [`Bypass_Board.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/4_bypass_board/Bypass_Board.kicad_pcb)<br>• [`Bypass_Board.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/4_bypass_board/Bypass_Board.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/4_bypass_board/drc_report.json) (**違反0 / 未結線0**) |
| **単体⑤** | **EXT. TRIGGER 基板**<br>(`5_ext_trigger_board`) | `24.60 × 24.20 mm`<br>(左側45°面取りタブ付) | 2点<br>(`J6, J15`) | [`Ext_Trigger_Board_gerbers.zip`](file:///d:/Kicad/lovetone_meatball/manufacturing/5_ext_trigger_board/Ext_Trigger_Board_gerbers.zip) | • [`Ext_Trigger_Board.kicad_pcb`](file:///d:/Kicad/lovetone_meatball/manufacturing/5_ext_trigger_board/Ext_Trigger_Board.kicad_pcb)<br>• [`Ext_Trigger_Board.pdf`](file:///d:/Kicad/lovetone_meatball/manufacturing/5_ext_trigger_board/Ext_Trigger_Board.pdf)<br>• [`drc_report.json`](file:///d:/Kicad/lovetone_meatball/manufacturing/5_ext_trigger_board/drc_report.json) (**違反0 / 未結線0**) |

---

## 8. 技術リファレンス・参照リンク集

世界中のリバースエンジニアリング・プロジェクト資料です。

* **Aion FX - Spectron (Lovetone Meatball Clone) ドキュメント (PDF)**
  https://aionfx.com/app/files/docs/spectron_documentation.pdf
  * 最も完成度の高い現代クローンのビルドドキュメント。詳細な回路図、ポット定数、LED/LDRの選定ノウハウが記載。
* **MusicPCB - Meat Sphere プロジェクト**
  http://musicpcb.com/pcbs/meat-sphere/
  * Meatball を 1590BB / 1590XX 筐体に収めるための実績ある PCB プロジェクト。
* **freestompboxes.org - Lovetone Meatball トレース＆回路解析スレッド**
  https://www.freestompboxes.org/viewtopic.php?t=6845
  * オリジナル実機の基板写真、定数解析、モディファイ（Moog フィルター MOD 等）の議論ログ。
* **SabroTone - Lovetone Meatball 回路図 & 実体配線図**
  https://www.sabrotone.com/
  * ハンドワイヤード・ユニバーサル基板向け配線図アーカイブ。