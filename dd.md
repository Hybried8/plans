# 📊 Security Analysis Streamlit App

This is the **analysis automation tool** instructions. These instructions assume you just got the folder.

---

## 1️⃣ Prerequisites

Before running the app on a **fresh laptop**, ensure you have:

- **Python 3.10+**  
  Download: https://www.python.org/downloads/  
  ✅ Check the box **"Add Python to PATH"** during installation.

---

## 2️⃣ Get the App

If you already have the `Charts` folder, place it somewhere easy to find.  
Example path on Windows:
```
C:\Users\<your-name>\Documents\Charts
```

Your folder should look like:
```
Charts/
├── app.py               # Main Streamlit script
├── mend.py               # Mend integration
├── bitsight.py           # BitSight integration
├── pentest.py            # PenTest module
├── snyk.py               # Snyk integration
├── scorecard.py          # Scorecard module
├── requirements.txt      # Python dependencies
└── README.md             # This file
```

---

## 3️⃣ Create a Virtual Environment

Open **Command Prompt / PowerShell** (Windows) or **Terminal** (macOS/Linux), then:

```bash
cd path/to/Charts
python -m venv venv
```

Activate the virtual environment:

- **Windows**
```bash
venv\Scripts\activate
```
- **macOS/Linux**
```bash
source venv/bin/activate
```

---

## 4️⃣ Install Dependencies

Inside the activated environment:

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

If `requirements.txt` is missing, install manually:

```bash
pip install streamlit pandas requests matplotlib plotly
```

---

## 5️⃣ Run the App

From inside the `Charts` folder (with the virtual environment activated):

```bash
streamlit run app.py
```

You’ll see something like:
```
Local URL: http://localhost:8501
```
Click the link or paste it into your browser.

---

## 6️⃣ Viewing Charts

The app supports charts using **matplotlib** and/or **plotly**.  
Ensure these libraries are installed (they’re in `requirements.txt`).  

Example inside the app:
```python
import matplotlib.pyplot as plt
import plotly.express as px
```

Charts will render **inline in Streamlit** automatically.

---

## 7️⃣ Common Issues & Fixes

### ❌ `streamlit: command not found`
You forgot to activate your virtual environment:
```bash
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
```

### ❌ `ModuleNotFoundError`
A required package is missing:
```bash
pip install <module-name>
```

### ❌ `Duplicate labels` or `cannot reindex on an axis with duplicate labels`
In your code, add:
```python
df = df.loc[:, ~df.columns.duplicated()]
```

---

## 8️⃣ Stopping the App

Press:
```
CTRL + C
```
in the terminal.

---

## 🔟 Relaunching Later

Whenever you want to run the app again:

1. Open a terminal
2. Navigate to the folder:
```bash
cd path/to/Charts
```
3. Activate virtual environment:
```bash
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
```
4. Run:
```bash
streamlit run app.py
```

---
