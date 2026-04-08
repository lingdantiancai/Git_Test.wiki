## 🎯 Force-Displacement Signal Processing & Visualization

A Python toolkit for **force-displacement test data** processing and interactive visualization. Built for materials testing and mechanical engineering workflows.

---

### 📦 What's Inside

| Module | Description |
|--------|-------------|
| [`agent_b_signal.py`](https://github.com/lingdantiancai/Git_Test/blob/main/agent_b_signal.py) | Signal processing library — outlier detection + Butterworth low-pass filter |
| [`line_plot.py`](https://github.com/lingdantiancai/Git_Test/blob/main/line_plot.py) | Animated force-displacement curve viewer with interactive controls |

---

### 🚀 Quick Start

```bash
# Install dependencies
pip install -r requirements.txt

# Run with your CSV data
python line_plot.py
```

> Drop your CSV file in the project directory — it will be detected automatically.

---

### 📖 Documentation

- **[[Signal Processing]]** — Outlier methods, low-pass filter, API reference
- **[[Visualization Guide]]** — GUI controls, customization, CSV format

---

### 🗂️ CSV Format

```csv
Time,Displacement,Force
(s),(mm),(N)
0.0000,0.0001,0.0011
0.0200,0.0002,0.0010
```

Row 1 = column names · Row 2 = units (auto-skipped) · Row 3+ = data

---

### 🔧 Dependencies

`numpy` · `pandas` · `scipy` · `matplotlib`
