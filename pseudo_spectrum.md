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
power_dbm = NOISEFLOOR_BASE + rng.normal(0, NOISEFLOOR_SD, NUM_POINTS)
```

生成したスペクトラム波形の例を次に示します。

<img src="https://github.com/torutk/SpectrumAnalyzer_Ui_demo/blob/main/images/simple_noise_floor.png" width="50%" />

