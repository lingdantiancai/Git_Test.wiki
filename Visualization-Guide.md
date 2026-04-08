## 📊 Visualization Guide

The `line_plot.py` module provides an interactive animated force-displacement curve viewer. It plots the complete curve progressively, point by point, with fixed axis ranges based on the full dataset.

---

### What You See

```
┌─────────────────────────────────────────────┐
│  Force vs Displacement (single plot)        │
│  ─── blue line, drawn progressively          │
│                                             │
│  Title: 力-位移曲线: <filename> - N/M 点     │
├─────────────────────────────────────────────┤
│  [Speed Slider: 1-500 点/秒]  [▶ 播放/暂停] │
└─────────────────────────────────────────────┘
```

The curve is drawn progressively from left to right — each frame adds more data points until the full force-displacement curve is revealed.

---

### Interactive Controls

| Control | Location | Function |
|---------|----------|----------|
| **Speed Slider** | Bottom-left | Adjust animation speed from 1 to 500 points/second |
| **播放 / 暂停 / 重播** | Bottom-right | Start, pause, or replay the animation |

---

### How It Works

1. **CSV Auto-detection** — Scans `*.csv` in the working directory and loads the first match
2. **Signal Processing** — Automatically applies the `agent_b_signal` pipeline (IQR outlier removal + Butterworth low-pass) before visualization
3. **Sampling Rate** — Estimated from the time column via `median(diff(time))`
4. **Progressive Drawing** — The curve is drawn point by point; each timer tick advances by `speed / timer_fps` points
5. **Fixed Axis Range** — Axis limits are computed from the full dataset with 5% padding, and stay fixed throughout the animation
6. **Timer-based Animation** — Uses `matplotlib.timer` at ~30 fps; the speed slider controls how many data points are added per frame

---

### CSV Format Requirements

Your CSV file should follow this structure:

```csv
Time,Displacement,Force
(s),(mm),(N)
0.0000,0.0001,0.0011
0.0200,0.0002,0.0010
0.0400,0.0001,0.0011
```

| Row | Content |
|-----|---------|
| Row 1 | Column names (used as axis labels) |
| Row 2 | Units — **automatically skipped** |
| Row 3+ | Numeric data |

> Any row with non-numeric values is dropped entirely (all columns together, so rows stay aligned).

---

### Customization

#### Change Default Speed

Edit the constant in `line_plot.py`:

```python
DEFAULT_SPEED = 50  # Default points per second
```

#### Adjust Signal Processing

Modify the `apply_signal_processing()` call in `main()`:

```python
# Use Hampel filter instead of IQR
disp_processed = process_signal(disp_series, fs=fs, outlier_method="hampel", lowpass_cutoff=2.0).values

# Skip processing entirely for raw data view
disp_processed = disp  # bypass signal processing
```

---

### Architecture

```
line_plot.py
├── load_csv()               — Parse CSV with unit-row handling
├── apply_signal_processing() — Wrapper around agent_b_signal
├── ForceDisplacementViewer   — Main visualization class
│   ├── _build_ui()          — Create figure, axes, sliders, buttons
│   ├── _tick()              — Timer callback: advance data points
│   ├── _on_speed_changed()  — Update speed from slider
│   ├── _on_pause_clicked()  — Toggle play / pause / replay
│   └── run()                — Start Timer + plt.show()
└── main()                    — Entry point
```
