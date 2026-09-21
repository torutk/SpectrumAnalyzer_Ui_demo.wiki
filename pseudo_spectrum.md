# スペクトラム波形の擬似生成

## スペクトラム波形の構成

典型的なスペクトラム波形は、ノイズフロアと各種信号波から構成されます。
また、いろいろな要因による変動、スパイクなどが発生します。

### 計算方針

あくまでそれらしいスペクトラム波形表示ができればいいので、リンクバジェットなどは考慮せず、簡潔な実装で生成します。
見た目の調整を行うので、電力値はログスケール（dBm単位）のままで波形を計算しています。

### ノイズフロア

通信波がないときの背景雑音（宇宙空間、大気、受信系機器の熱雑音）で、ある標準偏差でのランダムな信号となります。
疑似的に生成する方法として、ノイズフロアの平均電力値[dBm]に、正規分布の乱数で数dBmの変化を付けます。

```python
import numpy as np

FREQ_START = 3400e6
FREQ_STOP = 4200e6
NUM_POINTS = 10e3
NOISEFLOOR_BASE = -95
NOISEFLOOR_SD = 1.5

rng = np.random.default_rng(42)
noise_floor_dbm = NOISEFLOOR_BASE + rng.normal(0, NOISEFLOOR_SD, NUM_POINTS)
```

生成したスペクトラム波形の例を次に示します。

<img src="https://github.com/torutk/SpectrumAnalyzer_Ui_demo/blob/main/images/simple_noise_floor.png" width="50%" />

### QPSK変調信号

中心周波数、帯域幅、ロールオフ率を指定し、信号のピーク、Raised Cosine Filterのような滑らかな立ち上がり、立ち下がりを生成します。

次は、3.4GHzから4.2GHzの範囲で10KHz刻みで周波数列を作成、中心周波数を3.9GHz、帯域を10MHz、ロールオフ率を0.35と設定しています。

```python
freqs = np.arange(3400e6, 4200e6, 10e3)
center = 3900e6  # 中心周波数 Hz
bandwidth = 10e6  # 帯域 Hz
alpha = 0.35  # ロールオフ率
```

freqsの要素となる各周波数が、中心周波数からどれだけ離れているかを帯域を基準に次の式で算出します。
中心周波数から帯域内の場合は1以下、帯域外の場合は1以上となります。
```
x = np.abs(freqs - center) / (bandwidth / 2)
```

次に、上述の中心周波数からの距離に応じて信号レベルを定義
* 距離が @1 - alpha@ となる範囲は信号レベルを1
* 距離が @1 + alpha@ 以内となる距離は Cosine に基づき信号レベルを0から1への単調増加、1から0への単調減少
* 距離が @1 + alpha@ 以遠となる距離は信号レベルを0

```
shape = np.where(
    x <= (1.0 - alpha),
    1.0,
    np.where(
        x <= (1.0 + alpha),
        0.5 * (
            1.0 + np.cos(np.pi * (x - (1.0 - alpha)) / (alpha * 2))
        ),
        0.0
    )
)
```

生成される波形（信号レベルを0から1に正規化した）は次のようになります。

<img width="640" height="400" alt="simple_qpsk_model" src="https://github.com/user-attachments/assets/de043b77-566c-4170-ba80-d294b48c0d0e" />


