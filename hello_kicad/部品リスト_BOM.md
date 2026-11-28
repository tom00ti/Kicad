# DOD_Envelope_Filter_440 (DOD Envelope Filter 440™ Replica + Voice / Bass MOD) 部品リスト (Bill of Materials)

本部品リストは General Guitar Gadgets 公式 BOM（[ggg_ef440_bom.pdf](https://generalguitargadgets.com/pdf/ggg_ef440_bom.pdf) — *Version 2009 May26*）、公式回路図・レイアウト図（`ggg_ef440_sc.pdf` / `ggg_ef440_lo.pdf`）、および追加 MOD（**① Voice Up/Down 切替スイッチ**、**② Bass レンジ拡張 +47nF 切替スイッチ**）に準拠して作成しています。

---

## 1. 抵抗器（Resistors — 1/4W アキシャルリード・全 16 点）

| 部品記号 (Resistor ID) | 定数 (Value) | 4本帯カラーコード (3-band Marking + 誤差帯) | 5本帯カラーコード (4-band Marking + 誤差帯) | 回路上の役割 |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | **10kΩ** (`10k`) | 茶・黒・橙 (`brown-black-orange`) | 茶・黒・黒・赤 (`brown-black-black-red`) | 入力直列抵抗 |
| **R2** | **100kΩ** (`100k`) | 茶・黒・黄 (`brown-black-yellow`) | 茶・黒・黒・橙 (`brown-black-black-orange`) | 入力信号分岐抵抗 |
| **R3** | **100kΩ** (`100k`) | 茶・黒・黄 (`brown-black-yellow`) | 茶・黒・黒・橙 (`brown-black-black-orange`) | Vref バイアス供給抵抗 |
| **R4** | **10kΩ** (`10k`) | 茶・黒・橙 (`brown-black-orange`) | 茶・黒・黒・赤 (`brown-black-black-red`) | IC1a 反転入力ゲイン抵抗 |
| **R5** | **2.2MΩ** (`2M2`) | 赤・赤・緑 (`red-red-green`) | 赤・赤・黒・黄 (`red-red-black-yellow`) | IC1a 帰還抵抗（GGG Range拡張定数） |
| **R6** | **2.2kΩ** (`2k2`) | 赤・赤・赤 (`red-red-red`) | 赤・赤・黒・茶 (`red-red-black-brown`) | オプトカプラ LED 駆動抵抗 |
| **R7** | **22kΩ** (`22k`) | 赤・赤・橙 (`red-red-orange`) | 赤・赤・黒・赤 (`red-red-black-red`) | Vref 電源分圧（上側 +9V側） |
| **R8** | **22kΩ** (`22k`) | 赤・赤・橙 (`red-red-orange`) | 赤・赤・黒・赤 (`red-red-black-red`) | Vref 電源分圧（下側 GND側） |
| **R9** | **220kΩ** (`220k`) | 赤・赤・黄 (`red-red-yellow`) | 赤・赤・黒・橙 (`red-red-black-orange`) | LDR1 並列フィルター抵抗 |
| **R10** | **220kΩ** (`220k`) | 赤・赤・黄 (`red-red-yellow`) | 赤・赤・黒・橙 (`red-red-black-orange`) | LDR2 並列フィルター抵抗 |
| **R11** | **220kΩ** (`220k`) | 赤・赤・黄 (`red-red-yellow`) | 赤・赤・黒・橙 (`red-red-black-orange`) | IC1b 反転入力直列抵抗 |
| **R12** | **430kΩ** (`430k`) | 黄・橙・黄 (`yellow-orange-yellow`) | 黄・橙・黒・橙 (`yellow-orange-black-orange`) | IC1b 反転帰還抵抗 |
| **R13** | **100kΩ** (`100k`) | 茶・黒・黄 (`brown-black-yellow`) | 茶・黒・黒・橙 (`brown-black-black-orange`) | Level ポット上側バイアス抵抗 |
| **R14** | **22kΩ** (`22k`) | 赤・赤・橙 (`red-red-orange`) | 赤・赤・黒・赤 (`red-red-black-red`) | Level ポット下側バイアス抵抗 |
| **R17** | **1kΩ** (`1k`) | 茶・黒・赤 (`brown-black-red`) | 茶・黒・黒・茶 (`brown-black-black-brown`) | インジケータ LED (`D3`) 電流制限抵抗 |
| **R18** | **1.5MΩ** (`1M5`) | 茶・緑・緑 (`brown-green-green`) | 茶・緑・黒・黄 (`brown-green-black-yellow`) | 入力プルダウン抵抗（ポップノイズ防止） |

---

## 2. コンデンサ（Capacitors — 全 10 点：標準 8 点 ＋ Bass MOD 用 2 点）

| 部品記号 (Capacitor ID) | 定数 (Value) | 種類 (Type) | 印字コード (Possible Marking) | 回路上の役割 |
| :--- | :--- | :--- | :--- | :--- |
| **C1** | **0.01µF** (10nF) | フィルムコンデンサ (`Film`) | `103` | 入力カップリングコンデンサ |
| **C2** | **0.1µF** (100nF) | フィルムコンデンサ (`Film`) | `104` | Range ポット（`R16`）AC結合コンデンサ |
| **C3** | **4.7µF** | アルミ電解コンデンサ (`Aluminum Electrolytic`) | `4.7uF` (`4u7`) | IC1a 出力〜倍電圧検波結合（有極性） |
| **C4** | **1µF** | **無極性フィルムコンデンサ (`Film`)** ※Voice Down時の負電圧対応のため無極性推奨 | `1uF` (`105` / `1u`) | エンベロープ平滑コンデンサ（5mmピッチ・フィルム） |
| **C5** | **10µF** | アルミ電解コンデンサ (`Aluminum Electrolytic`) | `10uF` (`10u`) | Vref（4.5V）デカップリングコンデンサ |
| **C6** | **0.022µF** (22nF) | フィルムコンデンサ (`Film`) | `223` (レイアウト表記 `203`) | フィルター帰還コンデンサ 1（Guitar基本帯域） |
| **C7** | **0.022µF** (22nF) | フィルムコンデンサ (`Film`) | `223` (レイアウト表記 `203`) | フィルター結合コンデンサ 2（Guitar基本帯域） |
| **C8** | **0.047µF** (47nF) | フィルムコンデンサ (`Film`) | `473` | 出力カップリングコンデンサ |
| **C9** *(追加MOD)* | **0.047µF** (47nF) | フィルムコンデンサ (`Film`) | `473` | **Bass MOD用**：`C6`（22nF）に並列追加（合成 69nF） |
| **C10** *(追加MOD)* | **0.047µF** (47nF) | フィルムコンデンサ (`Film`) | `473` | **Bass MOD用**：`C7`（22nF）に並列追加（合成 69nF） |

---

## 3. ポテンショメータ（Potentiometers — 外装パネル実装・全 2 点）

| 回路図・レイアウト記号 | GGG BOM 表記 | 定数 (Value) | カーブ種別 (Type) | 基板接続パッド |
| :--- | :--- | :--- | :--- | :--- |
| **R15 (`Level`)** | `R7 - Level Control` ※BOM誤植 | **100kΩ** (`100k`) | **Aカーブ** (`Log Taper`) | 1番→`L1` / 2番→`L2` / 3番→`L3` |
| **R16 (`Range`)** | `R8 - Fuzz Control` ※BOM誤植 | **100kΩ** (`100k`) | **Aカーブ** (`Log Taper`) | 1・2番接続→`R2`パッド / 3番→`G` |

---

## 4. 半導体・オプトカプラ・スイッチ・外装パーツ（Other）

| 部品記号 (Part ID) | 部品名・型番 (Part Name) | 数量 | 実装場所・備考 |
| :--- | :--- | :---: | :--- |
| **IC1** | **TL022** または他のデュアルオペアンプ (`TL072`, `LM1458`, `RC4558` 等 + 8ピンDIPソケット推奨) | 1 | 基板実装 (`DIP-8`) |
| **D1** | **1N914** または **1N4148**（小信号スイッチングダイオード） | 1 | 基板実装 (`DO-35`) |
| **D2** | **1N914** または **1N4148**（小信号スイッチングダイオード） | 1 | 基板実装 (`DO-35`) |
| **OC1** (`VR1`) | **VTL5C4/2** Vactrols LED/LDR ユニット（5ピン・デュアルLDRフォトカプラ、Xvive `VTL5C4/2` 等） | 1 | 基板実装（レイアウト上は `VR1` 表記） |
| **D3** | **LED**（バイパス・インジケータ用 5mm / 3mm LED + LEDベゼル/クリップ） | 1 | 外装実装（アノード→基板 `L` パッド / カソード→`Sw1c`） |
| **J1** | **1/4インチ ステレオ（TRS）標準フォンジャック** (`Stereo quarter-inch jack`) | 1 | 外装実装 (`Input` — Ringで電池マイナスをON/OFF) |
| **J2** | **1/4インチ モノラル（TS）標準フォンジャック** (`Mono quarter-inch jack`) | 1 | 外装実装 (`Output`) |
| **J3** | **2.1mm DC電源ジャック** (`DC Jack` — センターマイナス・スイッチ付) | 1 | 外装実装 (`DC Power`) |
| **B1** | **9V角形電池 (006P)** ＋ **9Vバッテリースナップ** (`9v battery + 9v battery snap`) | 1 | 外装実装 |
| **Sw1** (`SW1〜SW3`) | **3PDT フットスイッチ** (`Heavy Duty 3PDT foot switch`) | 1 | 外装実装（トゥルーバイパス＋LED切替） |
| **SW_VOICE** (`SW4/SW5`) | **DPDT ミニトグルスイッチ ON-ON**（2回路2接点） *(追加MOD)* | 1 | 外装実装（**Voice Up / Down 切替**：基板下部 `VA, VK, VC, VG` パッドへ配線） |
| **SW_BASS** (`SW6/SW7`) | **DPDT ミニトグルスイッチ ON-ON**（2回路2接点） *(追加MOD)* | 1 | 外装実装（**Guitar / Bass レンジ切替**：基板下部 `B2, B1, B3, B4` パッドへ配線） |
| **その他外装・配線材** | **プリント基板 (`DOD_Envelope_Filter_440`)**、**アルミケース (`Hammond 125B / 1590BB` 等)**、**ノブ ×2**、**AWG24 撚り線 (`24 gauge stranded wire`)** | 1式 | — |

---

## 5. 追加 MOD スイッチ（基板下部パッド）配線ガイド

### ① Voice（Up / Down）切替スイッチ（`SW4 / SW5` — DPDT ON-ON ミニトグル）
DPDT スイッチの 6 端子（左列 1-2-3、右列 4-5-6）をたすき掛け（クロス配線）し、基板下部右寄りの **`VA`・`VK`・`VC`・`VG`** パッドへ接続します。
- **左コモン（2番）** ── 基板 **`VA`** パッド（`D1` アノード）
- **右コモン（5番）** ── 基板 **`VK`** パッド（`D2` カソード）
- **左上（1番）＋ 右下（6番）をジャンパ接続** ── 基板 **`VG`** パッド（`GND`）
- **左下（3番）＋ 右上（4番）をジャンパ接続** ── 基板 **`VC`** パッド（`C4.1 / R6.1`）
  - **Up モード時**：`VA → VG (GND)`、`VK → VC (C4/R6)` となり、ピッキングで高域へ開く純正エンベロープフィルターとして動作します。
  - **Down モード時**：`VK → VG (GND)`、`VA → VC (C4/R6)` となり、整流極性が反転してピッキングでフィルターが低域へ沈み込むシンセベース風スウィープに切り替わります（※Down モード時は `Level` ノブを上げることで初期の開き具合を設定し、ピッキングでそこからの沈み込み量をコントロールします）。

### ② Bass レンジ拡張（Guitar / Bass）切替スイッチ（`SW6 / SW7` — DPDT ON-ON ミニトグル）
DPDT スイッチの 2 回路を使って、基板上の **`C9`（47nF）** と **`C10`（47nF）** をそれぞれ `C6`（22nF）・`C7`（22nF）に並列接続します。基板下部左寄りの **`B2`・`B1`・`B3`・`B4`** パッドへ接続します。
- **回路A（左列 1番・2番）**：**`B1`** パッド（`C9.1`） ── **1番**、**`B2`** パッド（`Vref / C6.1`） ── **2番**（3番は未接続）
- **回路B（右列 4番・5番）**：**`B3`** パッド（`C10.1`） ── **4番**、**`B4`** パッド（`C7.1 / R10.2 / OC1.3`） ── **5番**（6番は未接続）
  - **Guitar（OFF）側**：`C6, C7 = 22nF` のみ（純正ギター帯域）。
  - **Bass（ON）側**：`C6 // C9 = 69nF`、`C7 // C10 = 69nF` となり、ベースの低音域にジャストフィットするフィルター帯域へワンタッチで切り替わります。
