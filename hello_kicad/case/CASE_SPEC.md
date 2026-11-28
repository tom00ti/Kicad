# DOD Envelope Filter 440（＋Voice / Bass MOD）ケース設計仕様書

本フォルダ（`case/`）には、DOD Envelope Filter 440 実機寸法および General Guitar Gadgets（GGG）資料（[仕様.md](../%E4%BB%95%E6%A7%98.md)）に基づき、今回設計した両面プリント基板（[DOD_Envelope_Filter_440.kicad_pcb](../DOD_Envelope_Filter_440.kicad_pcb)：`68.0 mm × 56.5 mm`）と **2つの追加 MOD スイッチ（Voice Up/Down・Bass +47nF）** が完璧に収まるよう設計した 3D ケースモデルおよび原寸大（1:1）穴あけ加工テンプレートを収録しています。

---

## 1. ケース基本寸法（DOD 440 実機準拠サイズ）

Web 上の DOD Envelope Filter 440 公称寸法（**縦 `117 mm` × 横 `73 mm` × 全高 `53 mm`** ※ノブ・スイッチ含む）をベースに、アルミダイキャスト筐体として設計しています。

| 項目 | 寸法 (mm) | 備考 |
| :--- | :--- | :--- |
| **外寸（縦 $L$ × 横 $W$）** | **`117.0 mm × 73.0 mm`** | DOD 440 オリジナル／2014年リイシュー実機と同寸（4.68" × 2.87"） |
| **ケース本体高さ（$H_{\text{body}}$）** | **`38.0 mm`** | 天面〜開口部までの高さ（スイッチ・ノブを含めた全高で約 53 mm） |
| **裏蓋厚み（$H_{\text{lid}}$）** | **`4.0 mm`** | シャーシ合計高さ：`42.0 mm` |
| **側壁肉厚 / 天面肉厚** | **`2.5 mm` / `3.0 mm`** | 外周角 $R3.0\text{ mm}$、天面エッジ $R1.5\text{ mm}$ フィレット |
| **内部有効空間（内寸）** | **`112.0 mm × 68.0 mm × 35.0 mm`** | 4隅に $8.0 \times 8.0\text{ mm}$ ネジボス（$\varnothing 3.2\text{ mm}$ 下穴、ピッチ `65.0 × 109.0 mm`） |
| **基板収納クリアランス** | **基板 `56.5 mm × 68.0 mm`** | 内幅 `68.0 mm` に対して基板の `56.5 mm` 辺を横向きに配置（左右各 `5.75 mm` の余裕）、面取り側を 3PDT スイッチへ向けて配置 |

---

## 2. 穴あけ加工座標・ドリル径一覧

ケース中心を原点 $(X, Y) = (0, 0)$（$+X$: 右方向、$+Y$: 奥／北方向、$Z=0$: ケース開口部底面、$Z=38\text{ mm}$: 天面表面）とした座標です。

### ① 天面（Top Panel — $Z = 38.0\text{ mm}$）

| 対象パーツ | 回路図記号 | 中心座標 $(X, Y)$ [mm] | 穴径（ドリル径） | 備考 |
| :--- | :--- | :---: | :---: | :--- |
| **LEVEL ポット**（左ノブ） | `R15` | **`(-18.0, +34.0)`** | **$\varnothing 7.2\text{ mm}$** | 16mm Alpha ポット（ノブ間隔 36.0 mm） |
| **RANGE ポット**（右ノブ） | `R16` | **`(+18.0, +34.0)`** | **$\varnothing 7.2\text{ mm}$** | 16mm Alpha ポット（ノブ間隔 36.0 mm） |
| **バイパス LED**（中央上） | `D3` | **`(  0.0, +26.0)`** | **$\varnothing 6.5\text{ mm}$** | 5mm LED ベゼル用 |
| **VOICE 切替スイッチ** *(MOD 1)* | `SW4 / SW5` | **`(-14.0, +12.0)`** | **$\varnothing 6.2\text{ mm}$** | DPDT ミニトグル（Up / Down 切替） |
| **BASS 切替スイッチ** *(MOD 2)* | `SW6 / SW7` | **`(+14.0, +12.0)`** | **$\varnothing 6.2\text{ mm}$** | DPDT ミニトグル（+47nF 並列切替） |
| **3PDT フットスイッチ** | `Sw1` (`SW1〜3`) | **`(  0.0, -32.0)`** | **$\varnothing 12.2\text{ mm}$** | トゥルーバイパス用フットスイッチ |

### ② 側面（Side Walls — 高さ $Z = 18.0\text{ mm}$）

| 対象パーツ | 回路図記号 | 配置面 | 中心位置 [mm] | 穴径（ドリル径） |
| :--- | :--- | :--- | :---: | :---: |
| **INPUT ジャック**（1/4" TRS ステレオ） | `J1` | **右側面** ($X = +36.5\text{ mm}$) | **$Y = +4.0,\ Z = 18.0$** | **$\varnothing 9.8\text{ mm}$** |
| **OUTPUT ジャック**（1/4" TS モノラル） | `J2` | **左側面** ($X = -36.5\text{ mm}$) | **$Y = +4.0,\ Z = 18.0$** | **$\varnothing 9.8\text{ mm}$** |
| **DC 9V 電源ジャック**（2.1mm） | `J3` | **奥側面** ($Y = +58.5\text{ mm}$) | **$X =  0.0,\ Z = 18.0$** | **$\varnothing 12.0\text{ mm}$** |

---

## 3. 収録ファイル一覧（`case/` フォルダ内）

1. **Fusion 360 ネイティブファイル**：
   - [DOD_Envelope_Filter_440_Case.f3d](file:///d:/Kicad/hello_kicad/case/DOD_Envelope_Filter_440_Case.f3d)（ケース本体＋裏蓋＋内部基板プレビュー一式）
2. **3D CAD（STEP 形式 — CNC加工・3D CAD用）**：
   - [DOD_Envelope_Filter_440_Case_Assembly.step](file:///d:/Kicad/hello_kicad/case/DOD_Envelope_Filter_440_Case_Assembly.step)（アセンブリ全体：ケース本体＋裏蓋＋内部基板）
   - [DOD440_Case_Body.step](file:///d:/Kicad/hello_kicad/case/DOD440_Case_Body.step)（ケース本体のみ）
   - [DOD440_Case_Lid.step](file:///d:/Kicad/hello_kicad/case/DOD440_Case_Lid.step)（裏蓋のみ）
3. **3D プリント用メッシュ（STL 形式）**：
   - [DOD440_Case_Body.stl](file:///d:/Kicad/hello_kicad/case/DOD440_Case_Body.stl)（ケース本体）
   - [DOD440_Case_Lid.stl](file:///d:/Kicad/hello_kicad/case/DOD440_Case_Lid.stl)（裏蓋）
4. **原寸大（1:1）穴あけ加工テンプレート＆プレビュー画像**：
   - [DOD_Envelope_Filter_440_Drill_Template.svg](file:///d:/Kicad/hello_kicad/case/DOD_Envelope_Filter_440_Drill_Template.svg)（A4 原寸印刷対応 SVG）
   - [Case_3D_Iso.png](file:///d:/Kicad/hello_kicad/case/Case_3D_Iso.png)（3D 外観アイソメ図）
   - [Case_Top_Panel.png](file:///d:/Kicad/hello_kicad/case/Case_Top_Panel.png)（天面穴配置図）
   - [Case_Internal_PCB_Fit.png](file:///d:/Kicad/hello_kicad/case/Case_Internal_PCB_Fit.png)（内部キャビティ＆基板収納確認図）

