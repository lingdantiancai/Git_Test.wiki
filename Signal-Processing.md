## 🔬 Signal Processing Pipeline

The `agent_b_signal.py` module provides a two-stage processing pipeline: **Outlier Removal → Low-pass Filtering** (order is configurable).

---

### Processing Flow

```
Raw Signal
    │
    ├─► [Stage 1] Outlier Detection ──► Replace outliers with NaN ──► Linear interpolation
    │
    └─► [Stage 2] Butterworth Low-pass Filter ──► Smoothed signal
```

Set `outliers_first=False` to reverse the order.

---

### Outlier Detection Methods

#### 1. IQR (Default)

Identifies outliers beyond `Q1 - k×IQR` and `Q3 + k×IQR`.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `iqr_k` | `1.5` | IQR multiplier — smaller values are more aggressive |

```python
process_signal(s, outlier_method="iqr", iqr_k=1.5)
```

#### 2. Z-score

Flags data points where `|z| > threshold`.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `zscore_thresh` | `3.0` | Z-score threshold — smaller values are more aggressive |

```python
process_signal(s, outlier_method="zscore", zscore_thresh=3.0)
```

#### 3. Hampel Filter

Sliding-window median-based detector, robust to local variations. Uses Median Absolute Deviation (MAD) with scaling factor `1.4826` for Gaussian consistency.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `hampel_window` | `11` | Half-window size for local statistics |
| `hampel_n_sigma` | `3.0` | Number of scaled MADs for threshold |

```python
process_signal(s, outlier_method="hampel", hampel_window=11, hampel_n_sigma=3.0)
```

> **Which to choose?**
> - **IQR** — fast, global, good for stationary signals
> - **Z-score** — assumes Gaussian distribution, sensitive to mean shifts
> - **Hampel** — local & robust, best for signals with drift or trends

---

### Butterworth Low-pass Filter

Uses `scipy.signal.butter` + `filtfilt` (zero-phase, no time shift).

| Parameter | Default | Description |
|-----------|---------|-------------|
| `fs` | `1.0` | Sampling rate in Hz |
| `lowpass_cutoff` | `fs/20` | Cutoff frequency in Hz |
| `lowpass_order` | `4` | Filter order |

**Edge handling:** When the signal is too short for `filtfilt`'s padding requirement, the signal is automatically edge-padded and trimmed — no crash.

```python
process_signal(s, fs=50.0, lowpass_cutoff=2.5, lowpass_order=4)
```

---

### Full API Reference

```python
process_signal(
    series,                  # pd.Series — input signal (required)
    *,
    fs=1.0,                  # Sampling rate (Hz)
    lowpass_cutoff=None,     # Cutoff freq (Hz), default = fs/20
    lowpass_order=4,         # Butterworth filter order
    outlier_method="iqr",    # "iqr" | "zscore" | "hampel"
    outliers_first=True,     # Outlier stage before low-pass?
    skip_outliers=False,     # Skip outlier removal
    skip_lowpass=False,      # Skip low-pass filter
    iqr_k=1.5,              # IQR multiplier
    zscore_thresh=3.0,       # Z-score threshold
    hampel_window=11,        # Hampel window size
    hampel_n_sigma=3.0,      # Hampel MAD threshold
) -> pd.Series
```

---

### Standalone Usage

```python
import pandas as pd
from agent_b_signal import process_signal

# Load raw data
raw_force = pd.Series([0.1, 0.2, 50.0, 0.15, 0.18, ...])

# Full pipeline
clean = process_signal(raw_force, fs=50.0)

# Only filter, no outlier removal
smooth = process_signal(raw_force, fs=50.0, skip_outliers=True)

# Hampel + custom cutoff
processed = process_signal(raw_force, fs=50.0, outlier_method="hampel", lowpass_cutoff=2.0)
```
