## 📊 Visualization Guide

The `line_plot.py` module provides an interactive animated plot for exploring force-displacement data in real time.

---

### What You See

```
┌─────────────────────────────────────────┐
│  Displacement vs Time (upper subplot)   │
│  ─── blue line with dot markers         │
├─────────────────────────────────────────┤
│  Force vs Time (lower subplot)          │
│  ─── red line with dot markers          │
├─────────────────────────────────────────┤
│  [Speed Slider: 1-100 fps]  [⏸ Pause]  │
└─────────────────────────────────────────┘
```

The plot uses a **sliding window** that advances through the data point by point, showing the most recent N points at any time.

---

### Interactive Controls

| Control | Location | Function |
|---------|----------|----------|
| **Speed Slider** | Bottom-left | Adjust animation speed from 1 to 100 frames/second |
| **Pause / Resume** | Bottom-right | Toggle animation playback |

---

### How It Works

1. **CSV Auto-detection** — Scans `*.csv` in the working directory and loads the first match
2. **Signal Processing** — Automatically applies the `agent_b_signal` pipeline (IQR outlier removal + Butterworth low-pass) before visualization
3. **Sampling Rate** — Estimated from the time column via `median(diff(time))`
4. **Sliding Window** — Displays up to `WINDOW_SIZE` (default 20) recent points
5. **Auto-scaling** — Y-axes adjust dynamically with 10% padding; X-axis expands when only one point is present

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

#### Change Window Size

Edit the constant in `line_plot.py`:

```python
WINDOW_SIZE = 50  # Show more points per frame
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
├── SignalViewer              — Main visualization class
│   ├── _build_ui()          — Create figure, axes, sliders, buttons
│   ├── _update()            — Animation frame callback
│   ├── _rescale_axis()      — Auto-scale with padding
│   └── run()                — Start FuncAnimation + plt.show()
└── main()                    — Entry point
```
