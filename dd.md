
```markdown
# 📊 Security Analysis Streamlit App

This is a **Streamlit-based security and vulnerability analysis dashboard** that integrates multiple scanning and reporting tools, including:

- **Mend** – Dependency scanning  
- **BitSight** – Security ratings  
- **Pentest** – Custom penetration testing scripts  
- **Snyk** – Vulnerability database checks  
- **Scorecard** – Open-source security scoring  
- **Charts** – Graphical summaries using matplotlib/plotly

The app lets you run multiple analyses, visualize results, and view detailed reports — all in one interface.

---

## 1️⃣ Prerequisites

Before running the app on a **fresh laptop**, ensure you have:

- **Python 3.10+**  
  Download: https://www.python.org/downloads/  
  ✅ Check the box **"Add Python to PATH"** during installation.

- **Git** *(optional, only if pulling from a repository)*  
  Download: https://git-scm.com/downloads

- **Internet connection** for API calls and data fetching.

---

## 2️⃣ Get the App

If you already have the `Chats` folder, place it somewhere easy to find.  
Example path on Windows:
```

C:\Users\<your-name>\Documents\Chats

```

Your folder should look like:
```

Chats/
├── app.py               # Main Streamlit script
├── mend.py               # Mend API integration
├── bitsight.py           # BitSight API integration
├── pentest.py            # PenTest module
├── snyk.py               # Snyk API integration
├── scorecard.py          # Scorecard module
├── requirements.txt      # Python dependencies
└── README.md             # This file

````

---

## 3️⃣ Create a Virtual Environment

Open **Command Prompt / PowerShell** (Windows) or **Terminal** (macOS/Linux), then:

```bash
cd path/to/Chats
python -m venv venv
````

Activate the virtual environment:

* **Windows**

```bash
venv\Scripts\activate
```

* **macOS/Linux**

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

*(Add any extra modules your scripts require, like `beautifulsoup4`, `openpyxl`, etc.)*

---

## 5️⃣ Set API Keys

Some modules require API keys. Set them as environment variables:

**Windows (PowerShell)**

```bash
setx MEND_API_KEY "your_key_here"
setx BITSIGHT_API_KEY "your_key_here"
setx SNYK_TOKEN "your_key_here"
```

**macOS/Linux**

```bash
export MEND_API_KEY="your_key_here"
export BITSIGHT_API_KEY="your_key_here"
export SNYK_TOKEN="your_key_here"
```

Restart your terminal after setting these.

---

## 6️⃣ Run the App

From inside the `Chats` folder (with the virtual environment activated):

```bash
streamlit run app.py
```

You’ll see something like:

```
Local URL: http://localhost:8501
```

Click the link or paste it into your browser.

---

## 7️⃣ Viewing Charts

The app supports charts using **matplotlib** and/or **plotly**.
Ensure these libraries are installed (they’re in `requirements.txt`).

Example inside the app:

```python
import matplotlib.pyplot as plt
import plotly.express as px
```

Charts will render **inline in Streamlit** automatically.

---

## 8️⃣ Common Issues & Fixes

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

### ❌ API authentication errors

Double-check API keys and environment variable setup.

---

## 9️⃣ Stopping the App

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
cd path/to/Chats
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

✅ You’re now ready to run your **Security Analysis Streamlit App** with chart support!

```
