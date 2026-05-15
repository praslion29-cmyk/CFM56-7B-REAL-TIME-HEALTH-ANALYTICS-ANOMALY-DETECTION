# ✈ CFM56 Engine Health Monitoring System

> **"The Power of Flight"** — Real-time engine health analytics & predictive maintenance platform for CFM56-7B turbofan engines.

---

## 📋 Overview

CFM56 Engine Health Monitoring System adalah aplikasi berbasis web yang dibangun dengan **Streamlit** untuk memonitor kondisi kesehatan mesin CFM56-7B secara real-time. Aplikasi ini mendukung dua metode input data dan menyediakan analisis lengkap mulai dari anomaly detection berbasis Machine Learning hingga analisis parameter manual per cycle.

---

## 🚀 Features

### 📂 Mode 1 — Upload CSV / Excel (Telemetry Analysis)
- Upload data telemetri engine dari file **CSV atau XLSX**
- **Anomaly Detection** menggunakan algoritma *Isolation Forest*
- **PCA (Principal Component Analysis)** untuk analisis multivariat
- **Health Score Index** otomatis (0–100%)
- Engine Status Bar dengan gradasi warna merah → kuning → hijau
- Visualisasi trend parameter interaktif (Plotly)
- Scatter plot anomali vs normal
- Rekomendasi maintenance otomatis berdasarkan health score
- Export hasil analisis ke **CSV**

### ✏️ Mode 2 — Manual Input (Start · Idle · Takeoff per Cycle)
- Input manual parameter per cycle: **Start, Ground Idle, Takeoff Power**
- Parameter yang dimonitor: EGT, N1, N2, Fuel Flow, Vibration, Oil Pressure, Oil Temperature
- Rule-based analysis engine sesuai limit CFM56-7B AMM
- **KPI Cards**: Health Score, Cycles, Max EGT, Abnormal Cycles
- Engine Status Bar gradasi (sama dengan Mode 1)
- **8 grafik trend** interaktif (2 kolom):
  - EGT Takeoff & EGT Idle
  - N1 Speed & N2 Speed
  - Vibration & Oil Pressure
  - Oil Temperature & Fuel Flow
- Health Score per Cycle (bar chart warna otomatis)
- **Export laporan PDF** lengkap

---

## 🛠 Installation

### 1. Clone atau download project

```bash
git clone https://github.com/yourrepo/cfm56-monitor.git
cd cfm56-monitor
```

### 2. (Opsional) Buat virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Jalankan aplikasi

```bash
streamlit run cfm56_combined.py
```

Aplikasi akan terbuka otomatis di browser: `http://localhost:8501`

---

## 📁 File Structure

```
📦 cfm56-monitor/
├── cfm56_combined.py       # Main application
├── requirements.txt        # Python dependencies
└── README.md               # Documentation
```

> **Catatan:** File `cfm56.png` sudah di-embed langsung ke dalam script sebagai base64, sehingga tidak perlu menyertakan file gambar terpisah.

---

## 📊 Parameter Limits (CFM56-7B Reference)

| Parameter        | Normal             | Caution          | Warning / Limit   |
|------------------|--------------------|------------------|-------------------|
| EGT Start        | < 700 °C           | 700–725 °C       | > 725 °C          |
| EGT Idle         | < 420 °C           | 420–450 °C       | > 450 °C          |
| EGT Takeoff      | < 900 °C           | 900–930 °C       | ≥ 950 °C (EXCEED) |
| N1 Idle          | ≤ 22 %             | —                | > 22 %            |
| N2 Idle          | ≤ 59 %             | —                | > 59 %            |
| N2 Takeoff       | ≤ 105 %            | —                | > 105 %           |
| Fuel Flow Idle   | ≤ 600              | —                | > 600             |
| Fuel Flow TO     | ≤ 5160             | —                | > 5160            |
| Vibration        | ≤ 3.0              | —                | > 3.0             |
| Oil Pressure Idle| 13–40 psi          | —                | Out of range      |
| Oil Pressure TO  | ≤ 60 psi           | —                | > 60 psi          |
| Oil Temperature  | ≤ 140 °C           | —                | > 140 °C          |

---

## 🧠 Algorithms (Mode 1)

| Algorithm              | Fungsi                                              |
|------------------------|-----------------------------------------------------|
| **Isolation Forest**   | Deteksi anomali pada data telemetri multivariat     |
| **Standard Scaler**    | Normalisasi fitur sebelum proses ML                 |
| **PCA (2 components)** | Reduksi dimensi untuk visualisasi distribusi data   |

### Health Score Formula
```
Health Score = max(0, 100 - anomaly_ratio × 100)
```

| Score     | Status  | Zone          |
|-----------|---------|---------------|
| > 85%     | NOMINAL | 🟢 Green Zone |
| 60–85%    | CAUTION | 🟡 Yellow Zone|
| < 60%     | ALERT   | 🔴 Red Zone   |

---

## 📦 Dependencies

| Library          | Fungsi                                        |
|------------------|-----------------------------------------------|
| `streamlit`      | Web application framework                     |
| `pandas`         | Data manipulation & analysis                  |
| `numpy`          | Numerical computation                         |
| `scikit-learn`   | Machine learning (Isolation Forest, PCA)      |
| `plotly`         | Interactive charts & visualization            |
| `fpdf2`          | PDF report generation                         |
| `openpyxl`       | Read/write Excel (.xlsx) files                |

---

## 📄 CSV Format (Mode 1)

Untuk Mode 1, file CSV/XLSX harus memiliki minimal **2 kolom numerik** dan minimal **10 baris data**. Contoh kolom yang direkomendasikan:

```
timestamp, EGT, N1, N2, fuel_flow, vibration, oil_pressure, oil_temp
```

Kolom dengan nama mengandung `time` atau `date` akan otomatis dideteksi sebagai sumbu waktu pada grafik trend.

---

## 👨‍💻 Author

**YA Prasetya**  
CFM56 Engine Monitoring System  
*Built with Streamlit & Python*

---

## 📝 License

This project is intended for internal maintenance monitoring purposes.  
Reference: CFM56-7B Aircraft Maintenance Manual (AMM).
