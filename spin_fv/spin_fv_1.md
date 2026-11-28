# Spin Semiconductor FV-1 グラニュラー / スタッター自作ペダル 設計ガイド

本ドキュメントは、Chase Bliss Audio（MOOD / Habit）や Red Panda（Particle / Tensor）の初期設計のベースとなった **Spin Semiconductor FV-1 DSP** を活用し、グラニュラー、スタッター、ピッチグリッチ等の変態飛道具エフェクターを自作（ハードウェア設計・EEPROMファームウェア書き込み・実装）するための包括的な設計仕様書です。

---

## 1. 全体アーキテクチャ概要

FV-1 は 28ピン SOIC パッケージの統合型オーディオDSPです。24bit AD/DA コンバータを内蔵し、外部クロック（32.768 kHz 水晶発振子）または内部クロックで動作します。外部 I2C EEPROM（24LC32A 等）を接続することで、自作・オープンソースの独自アルゴリズムを最大8プログラム格納・実行できます。

```
[ Guitar IN ]
      │
      ▼
[ 入力アナログ段 (Analog Buffer / Anti-Aliasing LPF: ~15kHz) ]
      │
      ▼
[ FV-1 (Pins 1/2: LIN/RIN) ] ──── (3 Potentiometers: POT0, POT1, POT2 [Pins 20~22] ── 0~3.3V)
      │                            │
      │── I2C Bus (SCK / SDA) ─────┴── [ 24LC32A EEPROM ] (Pins 14/15, 8 Programs)
      │                                       │
      │                                 [ 3-Bit Rotary Switch ] (Program Select: S0~S2 [Pins 16~18])
      ▼
[ FV-1 (Pins 28/27: LOUT/ROUT) ]
      │
      ▼
[ 出力アナログ段 (Reconstruction Filter LPF + Analog Dry/Wet Mix + Level) ]
      │
      ▼
[ Guitar OUT ]
```

---

## 2. ハードウェア回路設計仕様 (KiCad / 回路設計用)

### 2.1 電源回路仕様 (Power Supply)
FV-1 は **3.3V 単一電源** で動作します。9V DC（ギター用センターマイナス）から超低ノイズな LDO（低ドロップアウトレギュレータ）で 3.3V を生成します。

* **入力保護**: 逆接保護ダイオード（1N5817 等）、過電圧保護用ツェナーダイオード。
* **アナログ・デジタル分離**: 
  * 9V 入力部に LC フィルター（100μH インダクタ + 100μF 電解コンデンサ + 100nF セラミック）。
  * 3.3V レギュレータ：**MCP1700-3302E** または **LP2950-3.3**、**AMS1117-3.3**（ノイズ耐性に配慮）。
  * アナログ電源ライン（$V_{A}$）とデジタル電源ライン（$V_{D}$）の間にフェライトビーズまたは 10Ω 抵抗を配置し、パスコン（0.1μF + 10μF）を各電源ピン直近に配置。

### 2.2 入力・出力アナログ回路 (Op-Amp Buffer & Filter)
FV-1 の内蔵 AD/DA コンバータはサンプリング周波数 $f_s \approx 32.768\text{ kHz}$ です。ナイキスト周波数（約 16 kHz）付近での折り返し雑音（エイリアシング）を防ぐため、2次アクティブ・ローパスフィルタ（LPF）が必須です。

* **推奨オペアンプ**: **TL072**, **OPA2134**, **NE5532**（9V または $\pm 4.5V$ 仮想グランド駆動）
* **入力段**:
  * ハイインピーダンス・バッファ（$Z_{in} \approx 1\text{ M}\Omega$）
  * サレン・キー（Sallen-Key）型 2次 バタワース LPF（カットオフ周波数 $f_c \approx 14\text{ kHz} \sim 15\text{ kHz}$）
  * FV-1 の入力レンジは $0\text{V} \sim 3.3\text{V}$（バイアス基準電位：1.65V）のため、DC カットコンデンサ（1μFフィルム）を介して FV-1 の INL (Pin 1) / INR (Pin 2) に接続。
* **出力段**:
  * FV-1 の DAC 出力（Pin 27, 28）から DC カットを行い、同様に 2次 Reconstruction LPF（$f_c \approx 15\text{ kHz}$）を通す。
  * **アナログ・ドライ／ウェット・ブレンド回路**: デジタルレイテンシによる原音のコムフィルタ効果を回避するため、原音（完全アナログバッファ通過音）と DSP ウェット音をオペアンプによるミックス段または B テーパー Dual 2連ポットでミキシングすることを推奨。

### 2.3 FV-1 (SPN1001) 公式データシート準拠ピン配線

> [!IMPORTANT]
> Spin Semiconductor FV-1 (SPN1001) 28-pin SOIC の正確なピン配置（公式データシート準拠）は以下の通りです。KiCad でシンボル作成・配線する際は必ず以下のピン番号を使用してください。

| ピン番号 | ピン名 | 接続先・推奨回路定数 | 役割・機能 |
| :--- | :--- | :--- | :--- |
| **1** | **LIN** | 入力カップリング (1μF) + 直列 1kΩ + GND間 1nF | 左チャンネル・アナログ入力（内部 $V_{DD}/2$ バイアス） |
| **2** | **RIN** | 入力カップリング (1μF) + 直列 1kΩ + GND間 1nF（モノラル時はGNDへ1μF等で終端またはLINと並列） | 右チャンネル・アナログ入力 |
| **3** | **MID** | 10μF 電解 + 100nF セラミック (AGND) | 内部アナログ中点バイアス基準 ($V_{DD}/2 \approx 1.65\text{V}$) |
| **4** | **GND** | AGND（アナロググランド） | アナログ接地 |
| **5** | **CLIP** | 直列 330Ω〜1kΩ + LED 経由で +3.3V（またはオープン） | クリップ警告LED出力（オープンドレイン/アクティブLOWパルス） |
| **6** | **AVDD** | +3.3V (アナログ電源 + パスコン 100nF + 10μF) | アナログ電源 (+3.3V) |
| **7** | **GND** | AGND / DGND | 接地 |
| **8** | **DVDD** | +3.3V (デジタル電源 + パスコン 100nF) | デジタル電源 (+3.3V) |
| **9** | **X2** | 32.768 kHz 水晶発振子（他端） + 15pF〜22pF (GND) | 水晶発振子出力 |
| **10** | **X1** | 32.768 kHz 水晶発振子（一端） + 15pF〜22pF (GND) / 外部クロック入力 | 水晶発振子入力（10MΩバイアス抵抗内蔵） |
| **11** | **GND** | DGND（デジタルグランド） | デジタル接地 |
| **12** | **T1** | **GND 直結** | テストピン 1（通常動作時は必ず GND） |
| **13** | **T0** | **+3.3V へプルアップ (10kΩ または直結)** / 内部ROM使用時はGND | プログラムソース選択（**1 = 外部EEPROM**, 0 = 内蔵ROM） |
| **14** | **SCK** | EEPROM Pin 6 (SCL)（※内部プルアップあり、外部 2.2kΩ〜4.7kΩ 推奨） | I2C シリアルクロック |
| **15** | **SDA** | EEPROM Pin 5 (SDA)（※内部プルアップあり、外部 2.2kΩ〜4.7kΩ 推奨） | I2C シリアルデータ |
| **16** | **S0** | 10kΩ プルアップ (+3.3V) + ロータリースイッチ/ダイオードマトリクス | プログラム選択 LSB (Bit 0) |
| **17** | **S1** | 10kΩ プルアップ (+3.3V) + ロータリースイッチ/ダイオードマトリクス | プログラム選択 Bit 1 |
| **18** | **S2** | 10kΩ プルアップ (+3.3V) + ロータリースイッチ/ダイオードマトリクス | プログラム選択 MSB (Bit 2) |
| **19** | **GND** | DGND（デジタルグランド） | デジタル接地 |
| **20** | **POT0** | B100kΩ（またはB10k〜50kΩ）可変抵抗の中点 (0V〜3.3V) | パラメータ制御 ADC 入力 0 |
| **21** | **POT1** | B100kΩ（またはB10k〜50kΩ）可変抵抗の中点 (0V〜3.3V) | パラメータ制御 ADC 入力 1 |
| **22** | **POT2** | B100kΩ（またはB10k〜50kΩ）可変抵抗の中点 (0V〜3.3V) | パラメータ制御 ADC 入力 2 |
| **23** | **DVDD** | +3.3V (デジタル電源 + パスコン 100nF) | デジタル電源 (+3.3V) |
| **24** | **GND** | DGND（デジタルグランド） | デジタル接地 |
| **25** | **REFN** | AGND 直結 | ADC/DAC 負側リファレンス基準 (0V) |
| **26** | **REFP** | +3.3V 直結（または 47Ω〜100Ω 経由 + 1μF/100nF パスコン） | ADC/DAC 正側リファレンス基準 (+3.3V) |
| **27** | **ROUT** | 出力カップリングコンデンサ (1μF) 経由で出力 LPF へ（負荷 $\ge 10\text{k}\Omega$） | 右チャンネル・アナログ出力 |
| **28** | **LOUT** | 出力カップリングコンデンサ (1μF) 経由で出力 LPF へ（負荷 $\ge 10\text{k}\Omega$） | 左チャンネル・アナログ出力 |

---

## 3. EEPROM と プログラム選択回路

### 3.1 外部 EEPROM 仕様
* **推奨型番**: **Microchip 24LC32A** (4KB: 512 bytes × 8 programs) または **24LC64**
* **ピン配置**:
  * Pin 1, 2, 3 (A0, A1, A2): GND（I2C デバイスアドレス `0x50` 設定）
  * Pin 4 (VSS): GND
  * Pin 5 (SDA): **FV-1 Pin 15 (SDA)** + 4.7kΩ プルアップ抵抗 (+3.3V)
  * Pin 6 (SCL): **FV-1 Pin 14 (SCK)** + 4.7kΩ プルアップ抵抗 (+3.3V)
  * Pin 7 (WP): GND（通常運用時ライトプロテクト解除）
  * Pin 8 (VCC): +3.3V (+ 100nF パスコン)

### 3.2 プログラム切り替えスイッチ
FV-1 の **S0, S1, S2 ピン（Pin 16, 17, 18）** の状態（バイナリ `000`〜`111`）を切り替えることで、EEPROM 内の 8 種類のパッチを瞬時にロードできます（かつ **Pin 13 (T0) = HIGH (+3.3V)** に設定することで外部 EEPROM が有効化されます）。
* **ハードウェア実装**: 1回路8接点（1P8T）のバイナリコード・ロータリースイッチを使用するか、入手性の高い通常の **1P8T ロータリースイッチ + 1N4148 ダイオードマトリクス（7本）**、またはマイコン（ATtiny等）で制御。

---

## 4. 変態系 DSP コード・オープンソース資産

FV-1 の内部命令はアセンブラ（SpinAsm）で記述され、RAM容量は最大約 1秒（32,768 サンプル）です。ディレイポインタの急激なモジュレーションや小刻みなリードアドレスのループ、ピッチシフトエンジンを活用してグラニュラー／スタッターを構築します。

### 4.1 変態アルゴリズムの代表例（8バンク構成案）

1. **Granular Micro-Loop / Pitch Scatter (MOOD スタイル)**:
   * 入力バッファをリアルタイムに 10ms〜200ms の微小グレイン（粒子）に分割。
   * グレインのサイズ、再生方向（順再生/逆再生）、ピッチモジュレーションを POT0〜POT2 でコントロール。
2. **Dynamic Tap / Rhythmic Stutter (カッティング特化)**:
   * エンベロープフォロワーで強いピッキング（カッティングのアクセント）を検知。
   * トリガーがかかった瞬間、直前の 1/16 拍または 1/8 拍分をフリーズし、自動で細切れスタッターを生成。
3. **Tape Stop & Glitch Pitch Shifter (Tensor スタイル)**:
   * フットスイッチを踏んでいる間、再生速度を徐々にゼロ（完全停止）へ落とし込むテープストップ・エミュレーション。
4. **Pitch Tracking Ring Modulator**:
   * ピッチ周波数を追従し、不協和音を排した音楽的・金属的なベルモジュレーション。
5. **Reverse Pitch Delay**:
   * 1オクターブ上／下の逆再生グレインをディレイ残響とブレンド。
6. **Random Sample & Hold Filter / Delay**:
   * ランダム LFO がディレイタイムとローパスフィルターを同期してステップジャンプ。
7. **8-Step Arpeggiator Delay**:
   * 弾いたコード音を半音・オクターブ単位でステップ変化させてアルペジオ化。
8. **Shimmer Chaos Reverb**:
   * 非線形フィードバックと極端なピッチシフトによる無限持続発振空間。

### 4.2 主要オープンソース・リポジトリ
* **Holy City Audio (Spin Semiconductor 公式フォーラム・サンプル集)**:
  * ピッチシフター、リバース、フラッター、テープエコー等の基礎コードが網羅。
* **PedalPCB Community (Arachnid / Terrarium プロジェクト)**:
  * オープンソースの FV-1 プログラム（SpinCAD Designer ファイルや .spn ファイル）が多数共有。
* **GitHub オープンソースリポジトリ**:
  * 検索キーワード: `fv-1 spinasm granular delay`, `fv-1 pedals glitch`
  * 著名なプロジェクトとして、Granular Delay、Time Stretch、Glitch Stutter の `.spn` ソースが公開されています。

---

## 5. ファームウェア書き込み（EEPROM プログラミング環境）

### 5.1 開発フロー
1. **コード作成 / 編集**:
   * **SpinAsm**（公式アセンブラツール、Windows/Wine環境）または **SpinCAD Designer**（GUIによるノードベースDSPパッチ作成ツール）。
2. **アセンブル**:
   * `.spn` ソースコードをビルドし、マシン語バイナリ（各パッチ最大 512 バイト）を生成。
3. **8バンク・バイナリ結合**:
   * 8つのプログラム（512B × 8 = 4,096 バイト = 4KB）を1つの `.bin` または `.hex` ファイルに結合。
4. **EEPROM へのフラッシュ書き込み**:
   * **ハードウェア**: **CH341A USB プログラマ**（数百円〜千円程度で入手可能）
   * **ソフトウェア**: **AsProgrammer** または **NeoProgrammer**、`flashrom`（Linux/macOS）
   * EEPROM（24LC32A）をゼロプレッシャー（ZIF）ソケットまたは SOIC クリップで接続し、結合したバイナリデータを書き込む。
   * ※基板上に 4ピン（VCC, GND, SDA, SCL）のピンヘッダを設けておけば、基板に実装したまま再書き込み（In-System Programming: ISP）が可能です。

---

## 6. 自作・PCB 設計時の重要ノイズ対策（トラブルシューティング）

FV-1 は高感度なアナログ回路と高周波デジタルロジックが1チップに混載されているため、アートワーク設計を誤ると「デジタル由来の高周波ピー音」や「ノイズフロアの上昇」が発生します。

1. **4層基板（または徹底した2層ベタGND）の採用**:
   * JLCPCB や PCBWay で安価に製造できる 4層基板（Layer 1: Signal, Layer 2: GND Plane, Layer 3: Power, Layer 4: Signal）を強く推奨。
   * アナログGNDとデジタルGNDを分離し、FV-1 チップの直下または電源入力部で 1点結合（Star Ground）する。
2. **水晶発振子（32.768 kHz）の配置**:
   * **X1 (Pin 10)** と **X2 (Pin 9)** の極力至近に発振子と負荷容量（15pF〜22pF）を配置し、配線パターンを最短にする。下層にはベタGNDを敷き、クロックノイズが入力オペアンプに飛び移るのを防ぐ。
3. **パスコン（デカップリング）の距離**:
   * **Pin 6 (AVDD)**、**Pin 8 / Pin 23 (DVDD)**、**Pin 3 (MID)**、**Pin 26 (REFP)** のパスコンは、FV-1 のピンから 2mm 以内に配置する。
4. **ポット配線のシールド**:
   * **POT0〜POT2 (Pin 20〜22)** の端子に長いリード線を使用する場合、高周波ノイズを拾いやすくなります。基板直付けポットにするか、ピン直近に 10nF〜100nF のパスコンを GND 間に配置してノイズを落とす。

---

## 7. 参考回路・リファレンスデザイン（具体回路図・定数・BOM）

KiCad で回路図を入力する際のベースとなる、**公式データシート標準回路**と**ギターペダル定番リファレンス回路（PedalPCB Arachnid v2 準拠・TL074 アナログドライミックス方式）**、および**周辺拡張回路**の具体的な結線・定数をまとめます。

---

### 7.1 Spin Semiconductor 公式データシート標準回路 (Typical Application Circuit)
FV-1 チップ単体周りの最小・標準リファレンス結線です。

```
                     +3.3V (AVDD)                  +3.3V (DVDD)
                          │                             │
                  ┌───────┴───────┐             ┌───────┴───────┐
                [10uF]         [100nF]        [100nF]        [100nF]
                  │               │             │               │
                 AGND            AGND          DGND            DGND
                                  │             │
                  ┌───────────────┴─────────────┴───────────────┐
                  │               Pin 6 (AVDD)  Pin 8,23 (DVDD) │
  IN_L ──[1uF]──[1kΩ]──┬──► Pin 1 (LIN)          Pin 28 (LOUT) ─┼──[1uF]──┬──► OUT_L
                      [1nF]                                     │       [100kΩ]
                       │                                        │         │
                      AGND                       Pin 27 (ROUT) ─┼──[1uF]──┼──► OUT_R
                                                                │       [100kΩ]
  IN_R ──[1uF]──[1kΩ]──┬──► Pin 2 (RIN)                         │         │
                      [1nF]                      Pin 26 (REFP) ─┼─── +3.3V│
                       │                         Pin 25 (REFN) ─┼─── AGND ┴─── AGND
                      AGND  Pin 3 (MID)                         │
                              │      Spin Semiconductor         │
                            ┌─┴─┐         FV-1                  │
                         [10uF][100nF]  (SPN1001)               │
                            └─┬─┘                               │
                             AGND                Pin 5 (CLIP)  ─┼──[330Ω]──◄ LED ── +3.3V
                                                                │
              ┌──[32.768kHz]──┐                  Pin 12 (T1)   ─┼─── DGND
              ├──► Pin 10(X1) │                  Pin 13 (T0)   ─┼──[10kΩ]── +3.3V (外部EEPROM選択)
            [15pF]            ├──► Pin 9 (X2)                   │
              │             [15pF]               Pin 14 (SCK)  ─┼───┬──► 24LC32A Pin 6 (SCL)
             DGND             │                  Pin 15 (SDA)  ─┼─┐ └──[4.7kΩ]── +3.3V
                             DGND                               │ └────► 24LC32A Pin 5 (SDA)
                  └─────────────────────────────────────────────┘
                   Pin 4,7,11,19,24 (GND)
```

* **入力 RC フィルタ（Pin 1, 2 直近）**: 直列抵抗 `1kΩ` + シャントコンデンサ `1nF`（フィルムまたは C0G/NP0 セラミック）。カットオフ $f_c = \frac{1}{2\pi \cdot 1\text{k}\Omega \cdot 1\text{nF}} \approx 159\text{ kHz}$ の RF/高周波ノイズ除去フィルタとして機能します。
* **MID 端子（Pin 3）**: チップ内部の $V_{DD}/2$（約 1.65V）バイアス基準。`10μF` 電解 + `100nF` セラミックを AGND 間に最短接続します（※外部オペアンプのバイアス源として流用せず、FV-1 専用として浮かせてデカップリングするのが低ノイズ化の鉄則です）。
* **T0 / T1 設定（Pin 13, Pin 12）**:
  * `Pin 12 (T1)` は必ず **GND** に接続。
  * `Pin 13 (T0)` を **HIGH (+3.3V)** にすると外部 EEPROM（24LC32A）からプログラムを読み込み、**LOW (GND)** にすると内蔵 ROM の 8 エフェクト（コーラス/フランジャー/トレモロ/ピッチ/リバーブ等）で動作します。SPDT トグルスイッチを設ければ「内蔵ROM / 外部EEPROM」をワンタッチで切り替え可能です。

---

### 7.2 ギターペダル実践リファレンス回路（PedalPCB Arachnid v2 準拠 / TL074 1チップ構成）

自作ギターペダル界隈で最も実績のある **TL074（4回路入りオペアンプ）1個で入力バッファ・アンチエイリアス/リコンストラクションフィルタ・アナログドライ/ウェットミックス・出力ブースターを完結させるモノラル入出力リファレンス回路** です。

#### 信号経路・ブロック回路図 (TL074: IC1A〜IC1D)

```
[Guitar IN] ──┬──[R1: 1MΩ]── GND (ポップノイズ防止)
              │
              └──[C1: 100nF]──┬──► IC1A(+) [Pin 3] (入力バッファ)
                              │         │
                         [R2: 1MΩ]      └──► IC1A(-) [Pin 2] ──┬── IC1A_OUT [Pin 1]
                              │                                │
                             VREF (+4.5V)                      ├──► (Dry Path) ──[R5: 10kΩ]──► MIX Pot (Lug 1)
                                                               │
      ┌────────────────────────────────────────────────────────┘
      │ (DSP Send Path: 1次LPF + 入力減衰/結合)
      └──[R3: 1kΩ]──┬──[C3: 1uF]──► FV-1 Pin 1 (LIN)  (※Pin 2 RIN は 100nF で GND 終端)
                  [C4: 1nF]
                    │
                   GND

FV-1 Pin 28 (LOUT) ──[C6: 1uF]──[R4: 15kΩ]──┬──► IC1B(-) [Pin 6] (反転LPF / Wet Recovery)
  (または Pin 27 ROUT)                       │         │
                                             │   ┌─────┴────────────┐
                                             ├───┤ [R9: 15kΩ]       ├──┬── IC1B_OUT [Pin 7]
                                             │   │ [C2: 470pF] (LPF)│  │
                                             │   └──────────────────┘  └──[C8: 1uF]──[R10: 15kΩ]──► MIX Pot (Lug 3)
                                       IC1B(+) [Pin 5] ── VREF (+4.5V)

[MIX Pot: B10kΩ]
  ├── Lug 1 (Dry): IC1A_OUT から [C10: 1uF] + [R5: 10kΩ] 経由
  ├── Lug 3 (Wet): IC1B_OUT から [C8: 1uF] + [R10: 15kΩ] 経由
  └── Lug 2 (Wiper) ──[C11: 1uF]──┬──► IC1C(+) [Pin 10] (ミキシング・出力バッファ段)
                                  │
                             [R6: 100kΩ]
                                  │
                                 VREF (+4.5V)

IC1C(-) [Pin 9] ──┬──[R19: 15kΩ]──[C15: 1uF]── VREF (+4.5V)  (ゲイン約 +6dB 補正)
                  └──[R20: 15kΩ] (並列 C14: 220pF) ── IC1C_OUT [Pin 8]
                                                           │
                                                      [C12: 1uF~10uF]
                                                           │
                                                  ► VOLUME Pot (B100kΩ, Lug 3)
                                                           ├── Lug 2 (Wiper) ──► [Guitar OUT]
                                                           └── Lug 1 ──────────► GND
```
*(※IC1D [Pin 12, 13, 14] は VREF (+4.5V) のボルテージフォロワバッファとして割り当てるか、追加の2次サレンキーLPF段として使用します)*

#### リファレンス部品表 (BOM: Arachnid v2 ベース定数)

| リファレンス番号 | 定数・型番 | 種別・推奨パッケージ | 回路内の役割 |
| :--- | :--- | :--- | :--- |
| **IC1** | **TL074** (または OPA4134) | DIP-14 / SOIC-14 | 4回路JFET入力オペアンプ（バッファ・LPF・Mix・出力） |
| **IC2** | **24LC32A-I/P** (または SN) | DIP-8 / SOIC-8 | 32Kbit (4KB) I2C EEPROM（8プログラム格納） |
| **IC3** | **Spin FV-1 (SPN1001)** | SOIC-28 | オーディオ DSP 本体 |
| **IC4** | **L78L33** または **MCP1700-3302E** | TO-92 / SOT-23 | +3.3V レギュレータ（FV-1 / EEPROM 電源） |
| **X1** | **32.768 kHz** (AB38T 等) | 円筒型 (2×6mm) / SMD | システムクロック水晶発振子 |
| **R1, R2** | **1MΩ** | 金属皮膜抵抗 | 入力プルダウン(R1)、入力バイアス抵抗(R2) |
| **R3, R18, R22** | **1kΩ** | 金属皮膜抵抗 | FV-1 入力LPF抵抗(R3)、LED電流制限等 |
| **R4, R9, R10, R19, R20, R21** | **15kΩ** | 金属皮膜抵抗 | ウェット段LPF帰還抵抗 ($f_c \approx 22.5\text{ kHz}$ with 470pF)・ミキサー抵抗 |
| **R5, R14, R15** | **10kΩ** | 金属皮膜抵抗 | ドライミックス送り(R5)、S0〜S2/T0 プルアップ抵抗 |
| **R6, R7, R11, R16, R17** | **100kΩ** | 金属皮膜抵抗 | オペアンプ基準バイアス & VREF (+4.5V) 分圧抵抗 (R16/R17) |
| **R8, R12** | **100Ω** | 金属皮膜抵抗 | +9V 電源リップル除去フィルタ直列抵抗 |
| **R13** | **4.7kΩ** | 金属皮膜抵抗 | I2C バス (SDA/SCK) プルアップ抵抗 |
| **C1** | **100nF** (0.1μF) | フィルムコンデンサ | ギター入力 DC カットカップリング |
| **C2** | **470pF** (または 680pF) | C0G/NP0 セラミック | ウェット出力段 アクティブLPF帰還容量（680pF で $f_c \approx 15.6\text{ kHz}$） |
| **C3, C6, C8, C10, C11, C15** | **1μF** | フィルム / 積層セラミック | 各段オーディオ AC カップリングコンデンサ |
| **C4** | **1nF** (1000pF) | フィルム / C0G | FV-1 LIN ピン直近の高周波アンチエイリアス容量 |
| **C5** | **10μF** (16V以上) | アルミ電解 / タンタル | FV-1 Pin 3 (MID) デカップリング容量 |
| **C7** | **15pF** (×1 または ×2) | C0G/NP0 セラミック | 32.768 kHz 水晶発振子 負荷容量 |
| **C12** | **2.2nF** | フィルムコンデンサ | 高域ロールオフ調整用 |
| **C14** | **220pF** | C0G/NP0 セラミック | 最終出力オペアンプ段 発振防止・高域フィルタ |
| **C16** | **100μF** (25V) | アルミ電解コンデンサ | +9V 入力電源バルク平滑コンデンサ |
| **C17, C18** | **47μF** (16V) | アルミ電解コンデンサ | VREF (+4.5V) 平滑(C17)、+3.3V レギュレータ出力平滑(C18) |
| **D1** | **1N5817** | DO-41 / SOD-123 | 電源逆接保護ショットキーバリアダイオード |
| **D2〜D8** | **1N4148** (または 1N914) | DO-35 / SOD-323 | ロータリースイッチ 3-bit バイナリ変換ダイオードマトリクス |
| **CTRL1, 2, 3** | **B100kΩ** (または B50kΩ) | 16mm ポット | FV-1 POT0 (Pin 20), POT1 (Pin 21), POT2 (Pin 22) 制御 (3.3V〜GND) |
| **MIX** | **B10kΩ** | 16mm ポット | アナログ Dry / デジタル Wet バランス調整 |
| **VOLUME** | **B100kΩ** | 16mm ポット | 最終マスターアウトプット音量 |

---

### 7.3 1P8T ロータリースイッチ + ダイオードマトリクス回路（プログラム選択）

特殊なバイナリエンコード・ロータリースイッチを使わず、**一般的な 1回路8接点（1P8T）ロータリースイッチと 1N4148 ダイオード 7本** で FV-1 の `S0 (Pin 16)`, `S1 (Pin 17)`, `S2 (Pin 18)` を切り替える定番回路です。

* **基本動作**:
  * `S0`, `S1`, `S2` はそれぞれ `10kΩ` 抵抗で **+3.3V にプルアップ**（未接続時はすべて Logic `1`）。
  * ロータリースイッチの共通端子（Common / Wiper）を **GND** に接続。
  * 各接点（Lug 1〜8）から **カソード（帯側）をロータリースイッチ端子側、アノードを S0/S1/S2 側** に向けた 1N4148 ダイオードを接続し、LOW (`0`) に落としたいビットだけを引き抜きます。

#### ダイオード配線・真理値表

| スイッチ位置 | プログラム番号 | S2 (Pin 18) | S1 (Pin 17) | S0 (Pin 16) | スイッチ端子（Lug）に接続するダイオード（カソード＝スイッチ側） |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **Pos 1** | Program 0 | `0` | `0` | `0` | **3本**: `S0`, `S1`, `S2` すべてから Lug 1 へ接続（または 3回路分必要なため後述の省略法も可） |
| **Pos 2** | Program 1 | `0` | `0` | `1` | **2本**: `S1`, `S2` から Lug 2 へ接続 |
| **Pos 3** | Program 2 | `0` | `1` | `0` | **2本**: `S0`, `S2` から Lug 3 へ接続 |
| **Pos 4** | Program 3 | `0` | `1` | `1` | **1本**: `S2` から Lug 4 へ接続 |
| **Pos 5** | Program 4 | `1` | `0` | `0` | **2本**: `S0`, `S1` から Lug 5 へ接続 |
| **Pos 6** | Program 5 | `1` | `0` | `1` | **1本**: `S1` から Lug 6 へ接続 |
| **Pos 7** | Program 6 | `1` | `1` | `0` | **1本**: `S0` から Lug 7 へ接続 |
| **Pos 8** | Program 7 | `1` | `1` | `1` | **0本（未接続）**: すべてプルアップにより HIGH (`111`) |

> [!TIP]
> **ダイオード本数を 12本 → 9本（または反転ロジック）に減らす工夫**:
> プログラムの並び順（EEPROM に書き込むバンク順）を入れ替えて良ければ、「Pos 1 をオープン (`111`)、Pos 2〜4 をダイオード 1本ずつ (`110`, `101`, `011`)…」と割り当てられます。また、Arachnid のように `S0, S1, S2` を **10kΩ で GND にプルダウン** し、スイッチ Common を **+3.3V** にして HIGH (`1`) にしたいビットへダイオード（アノード＝スイッチ側、カソード＝S0〜S2側）を順方向接続する方式でも全く同じ本数（計12本、または直結ピンを利用して9本）で実装できます。

---

### 7.4 変態ペダル向け拡張回路（エクスプレッション・モメンタリフリーズ・外部クロック変調）

グラニュラー／スタッター／グリッチペダル（MOOD や Tensor、Particle 系）として完成度を高めるための 3つのハードウェア拡張回路です。

#### ① エクスプレッション・ペダル（TRSジャック）割り込み回路
任意のパラメータ（例：`POT0`＝グレインサイズやピッチ）を外部エクスプレッション・ペダルで足元制御する回路です。スイッチ付き TRS ステレオジャックを使用します。

```
+3.3V ──┬──────────────────────────► TRS Jack [Ring]
        │
        └──► Onboard POT0 (Lug 3)
             Onboard POT0 (Lug 2: Wiper) ──► TRS Jack [Tip Switch (Normal Closed)]
                                             TRS Jack [Tip] ──[1kΩ 保護抵抗]──┬──► FV-1 Pin 20 (POT0)
             Onboard POT0 (Lug 1) ──┬──────► TRS Jack [Sleeve]               [100nF] (ノイズ除去)
                                    │                                          │
                                   GND                                        GND
```
* プラグ未挿入時は基板上の `POT0` のワイパー電圧がそのまま FV-1 Pin 20 に入力され、TRS プラグを挿すとスイッチが切れて外部ペダルの可変抵抗（0V〜3.3V）に自動で切り替わります。
* 外部ケーブルからの ESD（静電気）や高周波ノイズから FV-1 の ADC ピンを守るため、**直列 `1kΩ` 抵抗 + GND間 `100nF` コンデンサ + 3.3Vクランプ用ショットキーダイオード（BAT54S 等）** を入れると万全です。

#### ② モメンタリ・フリーズ / グリッチ・フットスイッチ回路
フットスイッチを踏んでいる間だけ特定の POT 端子（例：`POT2`）を強制的に `3.3V (MAX)` または `0V (MIN)` にジャンプさせ、SpinAsm コード内のフリーズループやテープストップを発動させる回路です。

```
Onboard POT2 (Wiper) ──[10kΩ]──┬──► FV-1 Pin 22 (POT2)
                               │
                 [Momentary SPST Footswitch (Normally Open)]
                               │
                             +3.3V (または GND)
```
* ワイパーと FV-1 ピンの間に `10kΩ` のアイソレーション抵抗を挟むことで、ポットが最小（GND）に回り切っていても、モメンタリスイッチを踏んだ瞬間に電源ショートを起こすことなく安全に Pin 22 を `+3.3V` へ引き上げられます。
* さらにスイッチ端子と並列に電解コンデンサ（`1μF`〜`22μF`）を追加すると、電圧がスロープ状に変化し、**アナログ的なグライド／テープストップ加減速（Ramp機能）** がハードウェアだけで実現できます。

#### ③ 外部可変クロック注入回路（Chase Bliss MOOD / Red Panda 風タイムストレッチ＆ローファイ化）
FV-1 のシステムクロック（通常 32.768 kHz）を外部 VCO / マイコン（**Electric Druid StompLFO / TapLFO**、**CD4046 PLL**、**ATtiny85**、**RP2040** 等）から **Pin 10 (X1)** に直接注入（3.3V CMOS 矩形波、約 `8 kHz 〜 55 kHz`）する改造回路です。

```
[3.3V Clock Generator (CD4046 / ATtiny / RP2040 PWM)]
       │ (0V ~ 3.3V Square Wave: 10kHz ~ 50kHz)
       └──[100nF]──[330Ω]──► FV-1 Pin 10 (X1)   (※水晶発振子 X1 と負荷容量は実装しない)
                             FV-1 Pin 9  (X2) ──► 未接続 (Open)
```
* **効果**: クロック周波数を下げるとディレイタイム／グレインバッファ長が最大 3〜4倍に引き伸ばされると同時にサンプリングレートが低下し、Chase Bliss Audio **MOOD** の Clock ノブのような独特のエイリアシング・ローファイ・タイムストレッチ＆ピッチドロップ効果が全アルゴリズム共通で得られます。

---

### 7.5 公式ビルドガイド・回路図 PDF リファレンス集とプラットフォーム比較

自作ペダル設計時に直接参照できる公式回路図・ビルドガイド PDF と、よく比較される **Arachnid (FV-1)** と **Terrarium V2 (Daisy Seed)** の回路構成の違いを整理します。

#### ① 公式回路図・ビルドガイド PDF リンク一覧
* **Spin Semiconductor 公式**:
  * [FV-1 (SPN1001) Official Datasheet (PDF)](http://www.spinsemi.com/Products/datasheets/spn1001/FV-1.pdf) — ピン配置・標準アプリケーション回路・電気的特性
  * [SPN1001-DEVB Official Development Board Schematic (PDF)](http://www.spinsemi.com/Products/appnotes/spn1001-dev/SPN1001-DEVB_sch.pdf) — **Spin Semiconductor 純正開発ボードの公式回路図**
  * [SpinAsm User Manual (PDF)](http://www.spinsemi.com/Products/datasheets/spn1001-dev/SPINAsmUserManual.pdf) — アセンブラ命令セット・開発ボード仕様書
* **PedalPCB FV-1 プラットフォーム（回路図・部品表・基板レイアウト収録）**:
  * [PedalPCB Arachnid v2 Build Guide (PDF)](https://docs.pedalpcb.com/project/Arachnid.pdf) — **8バンク・ロータリー切替 FV-1 標準マルチプラットフォーム（TL074 採用）**
  * [PedalPCB Pythagoras v3 Build Guide (PDF)](https://docs.pedalpcb.com/project/Pythagoras.pdf) — **3ポジショントグルスイッチ（3プログラム選択）のコンパクトな FV-1 回路**
  * [PedalPCB Octagon MultiFX Build Guide (PDF)](https://docs.pedalpcb.com/project/Octagon.pdf) — **内部ROM 8種 / 外部EEPROM 8種切替対応 FV-1 回路**
* **PedalPCB 次世代 DSP プラットフォーム（比較リファレンス）**:
  * [PedalPCB Terrarium V2 Platform Build Guide (PDF)](https://docs.pedalpcb.com/project/TerrariumV2-PedalPCB.pdf) — **Electro-Smith Daisy Seed 搭載用 DSP ペダル基板（TL072 採用）**

---

#### ② Arachnid (`Arachnid.pdf`) と Terrarium V2 (`TerrariumV2-PedalPCB.pdf`) の回路設計比較

> [!NOTE]
> セクション 4.2 で触れた **Arachnid** と **Terrarium V2** はどちらも PedalPCB を代表する自作 DSP プラットフォームですが、**搭載する DSP コアとアナログ入出力回路が根本的に異なります**。

| 比較項目 | **Arachnid v2** ([Arachnid.pdf](https://docs.pedalpcb.com/project/Arachnid.pdf)) | **Terrarium V2** ([TerrariumV2-PedalPCB.pdf](https://docs.pedalpcb.com/project/TerrariumV2-PedalPCB.pdf)) |
| :--- | :--- | :--- |
| **コア DSP / マイコン** | **Spin Semiconductor FV-1** (SOIC-28 単体IC) + **24LC32A** EEPROM | **Electro-Smith Daisy Seed** (STM32H750 ARM Cortex-M7 480MHz + 64MB SDRAM) |
| **最大ディレイ / ループ時間** | 約 **1.0 秒** (32,768 サンプル @ 32.768 kHz) | 最大 **数分〜10分以上** (64MB SDRAM により長尺ルーパー・マルチグレイン可能) |
| **オペアンプ構成** | **TL074 (4回路)**：入力バッファ + Wet LPF + **アナログDry/Wetミキサー** + 出力アンプ | **TL072 (2回路)**：入力ハイインピーダンスバッファ (IC1A) + 出力バッファ (IC1B) |
| **ドライ音（原音）経路** | **完全アナログ・ドライパス**（`MIX` B10k ポットでアナログ原音とDSP音をブレンド） | **デジタル・ドライパス**（ADC→Daisy Seed内部でDry/Wet混合→DAC） |
| **電源レギュレータ** | **L78L33** (+9V から **+3.3V** を生成して FV-1 と EEPROM に供給) | **L78L05** (+9V から **+5V** を生成して LED 等を駆動、Daisy Seed へは +9V VIN 供給) |
| **操作系インターフェース** | ・パラメータポット ×3 (`B100k`: POT0〜2)<br>・Mix (`B10k`) / Volume (`B100k`)<br>・1P8T ロータリースイッチ ×1 | ・パラメータポット ×6 (`B10k` ×6: Daisy ADCへ接続)<br>・SPDT トグルスイッチ ×4 (`SW1〜SW4`: GPIO)<br>・モメンタリフットスイッチ ×2 (`FS1, FS2`) + LED ×2 |
| **開発言語・ツール** | **SpinAsm** (.spn アセンブラ) / **SpinCAD Designer** (GUI) | **C++ (DaisySP)** / **Arduino** / **PureData (hvcc)** / **Max RNBO / gen~** |

---

#### ③ Terrarium V2 (`TerrariumV2-PedalPCB.pdf`) の入出力アナログ回路定数（参考抜粋）
FV-1 の代わりに Daisy Seed を用いて本格的な長時間グラニュラー・スタッター・ルーパー（Red Panda Tensor や Chase Bliss Habit 相当）を設計する場合、または FV-1 でデジタルミックス前提のシンプルな TL072 入出力回路を組む場合の参考定数です。

```
[Guitar IN] ──┬──[R1: 1MΩ]── GND
              └──[C2: 1uF]──┬──► IC1A(+) [TL072 Pin 3]
                            │         │ (並列 C1: 100pF 高周波位相補償/RF除去)
                       [R2: 1MΩ]      └──► IC1A(-) [Pin 2] ──┬── IC1A_OUT [Pin 1]
                            │                                │
                           VREF (+4.5V)                      └──[C3: 1uF]──► DSP Audio IN

DSP Audio OUT ──[C4: 1uF]──┬──► IC1B(+) [TL072 Pin 5]
                           │         │
                      [R3: 1MΩ]      └──► IC1B(-) [Pin 6] ──┬── IC1B_OUT [Pin 7]
                           │                                │
                          VREF (+4.5V)                      └──[C5: 1uF]──[R4: 100Ω]──► [Guitar OUT]
```
* **BOM 定数（Terrarium V2）**:
  * **IC1**: `TL072` (Dual Op-Amp)
  * **IC2**: `L78L05` (+5V Regulator)
  * **R1, R2, R3**: `1MΩ`（入力プルダウン、入出力オペアンプ +4.5V バイアス供給）
  * **R4**: `100Ω`（出力インピーダンス保護抵抗）
  * **R5, R6**: `100kΩ`（+9V から VREF +4.5V を作る分圧抵抗）
  * **R7, R8**: `4.7kΩ`（LED 電流制限抵抗）
  * **C1**: `100pF` セラミック（帰還ループ高周波発振防止）
  * **C2, C3, C4, C5, C6**: `1μF` MLCC（オーディオ入出力 AC カップリングおよびパスコン）
  * **C100**: `100μF` 電解（+9V 電源平滑）、**C101**: `47μF` 電解（VREF +4.5V 平滑）
  * **D100**: `1N5817`（電源逆接保護ショットキーダイオード）
  * **POT1〜POT6**: `B10kΩ` ×6（3.3V〜GND 間の分圧を Daisy Seed の ADC ピンへ入力）

---

## 8. プリント基板（PCB）・フルキット・主要パーツ購入ガイド

KiCad でゼロからオリジナル基板を設計・発注する以外にも、実績ある市販プリント基板（FV-1 実装済みオプションあり）や部品一式が揃ったフルキットを個人輸入・国内通販で入手できます。

---

### 8.1 市販プリント基板（PCB単体 / FV-1実装済み基板）の購入先
米国の **PedalPCB 公式ストア** から直接購入可能です（日本への国際配送対応）。表面実装（SOIC-28）の FV-1 チップをあらかじめ基板にハンダ付けした状態で届けてくれるオプション（Pre-Soldered）があるため、細かい SMD ハンダ付けに不安がある場合に最適です。

* **[PedalPCB - Arachnid MultiFX Platform](https://www.pedalpcb.com/product/arachnid/)（FV-1用 8バンク標準基板）**
  * **基板単体**: \$12.00
  * **FV-1 IC Pre-Soldered（FV-1実装済みオプション）**: +\$20.00（合計 **\$32.00**）
  * **[Custom EEPROM Builder](https://www.pedalpcb.com/product/eeprombuilder/)（約 \$5.00）**: 好きなアルゴリズムを 8 個選んで書き込み済み EEPROM（24LC32A）として同時注文可能。もちろん白紙の 24LC32A を用意して自作プログラムを書き込むこともできます。
* **[PedalPCB - FV-1 Development PCB](https://www.pedalpcb.com/product/fv1dev/)（USBプログラマ一体型 開発ボード）**
  * 基板上に USB 書き込みインターフェース（CH341A 相当）が統合されており、**エフェクターに USB ケーブルを挿すだけで PC から直接 EEPROM を書き換えられる**開発特化型ボードです。
* **[PedalPCB - Terrarium Platform](https://www.pedalpcb.com/product/pcb351/)（Daisy Seed用 DSP基板）**
  * **基板単体**: \$10.00〜\$12.00（※別途 Electro-Smith Daisy Seed 本体 約 \$25〜\$30 が必要）

---

### 8.2 部品一式が揃った「フルキット」の購入先
抵抗・コンデンサ・ポット・1P8T ロータリースイッチ・ジャック等を個別に買い集める手間を省きたい場合、ドイツの老舗エフェクターパーツ専門店 **Das Musikding** が PedalPCB 公式ライセンスのもと**部品一式セット（DIYキット）**を販売しています（日本発送対応・PayPal可）。

* **[Musikding - Arachnid MultiFX Platform Kit](https://www.musikding.de/Arachnid-MultiFX-Platform-kit)**
  * Arachnid 基板（FV-1 ハンダ付け済みオプション等）、1P8T ミニロータリースイッチ、ポット一式、抵抗・コンデンサ、3PDT フットスイッチ、ジャック類がすべて同梱。
  * オプションで穴あけ加工・塗装済みのアルミケース（125B サイズ）も同時選択可能です。
* **[Musikding - Terrarium Platform Kit](https://www.musikding.de/Terrarium-Platform-Bausatz_1)**
  * Terrarium 基板と周辺パーツ一式のセット（※Daisy Seed モジュールのみ別途購入）。

---

### 8.3 KiCadで自作基板を起こす場合のチップ・電子部品購入先
本ドキュメントの回路をベースに KiCad で独自回路（外部クロック注入やモメンタリ・フリーズスイッチ、エクスプレッション端子追加など）を設計し、**JLCPCB** や **PCBWay** 等へ基板製造（または PCBA 表面実装サービス）を発注する場合のパーツ入手先です。

#### ① Spin Semiconductor FV-1 (SPN1001) IC 単体（相場：約 \$14〜\$18）
* **海外正規取扱店（推奨）**:
  * [PedalPCB - Spin FV-1 IC 単体販売ページ](https://www.pedalpcb.com/product/fv1x/)
  * [Experimental Noize（Spin Semiconductor 北米公式ディストリビューター）](http://www.experimentalnoize.com/)
  * [Spin Semiconductor 公式ディストリビューター一覧ページ](http://www.spinsemi.com/distributors.html)（Profusion 等の正規代理店案内）
  * [Amplified Parts (Antique Electronic Supply)](https://www.amplifiedparts.com/) / [Banzai Music (ドイツ)](https://www.banzaimusic.com/)（サイト内検索で `FV-1` を検索）

> [!CAUTION]
> **偽造チップ（リマーク品）への注意**:
> AliExpress や eBay 等で極端に安価（数百円〜\$5程度）で販売されている FV-1 には、別チップの表面を削って刻印し直した偽物や不良品が混在しています。必ず上記のエフェクター専門パーツショップから購入してください。

#### ② その他の電子部品（日本国内で 100% 調達可能）
* **秋月電子通商** ([akizukidenshi.com](https://akizukidenshi.com/)):
  * `TL074` / `TL072`、`24LC32A` / `24LC64`、`L78L33` / `MCP1700-3302E`、`32.768 kHz` 水晶発振子、`1N4148`、`1N5817`、CH341A プログラマ、ピンヘッダ・ICソケット類。
* **ギャレットオーディオ (Garrettaudio)** ([garrettaudio.com](https://www.garrettaudio.com/)) / **千石電商** ([sengoku.co.jp](https://www.sengoku.co.jp/)):
  * エフェクター特有の機構部品（**1P8T ミニロータリースイッチ**、**Alpha製 16mm 基板取付用ポット B10k/B100k**、3PDT フットスイッチ、モメンタリスイッチ、スイッチ付き TRS ステレオジャック、Hammond 125B / 1590B アルミダイキャストケース、フィルムコンデンサ）。
* **Mouser Japan / DigiKey**:
  * **Electro-Smith Daisy Seed** 本体、高精度 C0G/NP0 セラミックコンデンサ、オーディオ用オペアンプ（`OPA2134` / `OPA4134`）等をまとめて購入する場合に便利です。

