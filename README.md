# 💰 Personal Finance Tracker & AI Advisor

---

## 1. 📋 About the Project

**Personal Finance Tracker & AI Advisor** is a desktop application built with Python and Tkinter that helps you track your daily income and expenses — and gives you **AI-powered financial advice** based on your real spending data.

### What it does:
- Track all your **income and expenses** across multiple categories
- View a live **dashboard** showing total income, expenses, savings, and transaction count
- Visualise your spending with **3 interactive charts** (expense pie chart, monthly income vs expense bar chart, monthly savings chart)
- Get **detailed AI financial advice** powered by Google Gemini (free) — including red flags, action steps, investment suggestions, and 3-month goals
- All data is **saved locally** on your computer in a JSON file — no cloud, no login required

### Key Features:
| Feature | Description |
|---|---|
| 📊 Dashboard | Live summary cards with income, expenses, savings |
| 💳 Transactions | Add, delete, and filter transactions by type and category |
| 📈 Charts | Pie chart, bar chart, and savings chart using Matplotlib |
| 🤖 AI Advisor | Google Gemini AI gives personalised financial tips |
| 🔒 Secure | API key stored locally, never uploaded anywhere |
| 💾 Persistent | All data auto-saved to `finance_data.json` |

---

## 2. 📁 File Structure

```
personal-finance-tracker/
│
├── personal_finance_tracker.py   # Main application file (all code)
├── finance_data.json             # Auto-created: stores all your transactions
├── config.json                   # Auto-created: stores your Gemini API key
└── README.md                     # This file
```

### File descriptions:

**`personal_finance_tracker.py`**
The entire application in a single Python file. Contains:
- `load_data()` / `save_data()` — reads and writes transaction data
- `get_ai_advice()` — calls Google Gemini API in a background thread
- `FinanceApp` — main Tkinter window with all 4 tabs
- `APIKeyDialog` — popup for entering your Gemini API key
- Chart rendering using Matplotlib embedded in Tkinter

**`finance_data.json`** *(auto-created on first run)*
Stores all your transactions in this format:
```json
{
  "transactions": [
    {
      "id": 1742123456.789,
      "type": "Income",
      "category": "Salary",
      "amount": 85000.00,
      "note": "Monthly salary",
      "date": "2026-03-01"
    }
  ]
}
```

**`config.json`** *(auto-created when you save your API key)*
Stores your Gemini API key locally:
```json
{
  "gemini_api_key": "AIzaXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
```

---

## 3. 🛠️ Requirements & Installation

### ✅ Prerequisites

| Requirement | Version | Notes |
|---|---|---|
| Python | 3.8 or above | Must be installed on your system |
| pip | Latest | Comes with Python |
| Google Account | Any | Needed to get free Gemini API key |
| Internet | Required | Only for AI Advice feature |

---

### 📦 Python Libraries Needed

| Library | Purpose | Built-in? |
|---|---|---|
| `tkinter` | GUI framework — all windows, buttons, tabs | ✅ Yes (comes with Python) |
| `matplotlib` | Charts and graphs | ❌ Needs install |
| `requests` | Calls the Gemini AI API | ❌ Needs install |
| `json` | Reads/writes data files | ✅ Yes |
| `datetime` | Handles dates | ✅ Yes |
| `threading` | Runs AI call in background | ✅ Yes |
| `os` | File path checks | ✅ Yes |
| `re` | Text formatting for AI output | ✅ Yes |

---

### 🚀 Step-by-Step Installation

#### Step 1 — Install Python
Download and install Python 3.8+ from:
👉 https://www.python.org/downloads/

> ⚠️ During installation on Windows, make sure to check **"Add Python to PATH"**

Verify installation:
```bash
python --version
```

---

#### Step 2 — Install required libraries

Open your terminal (Command Prompt on Windows) and run:

```bash
pip install matplotlib requests
```

To verify they installed correctly:
```bash
pip show matplotlib
pip show requests
```

---

#### Step 3 — Get your FREE Google Gemini API Key

1. Go to → **https://aistudio.google.com/app/apikey**
2. Sign in with your Google account
3. Click **"Create API key"**
4. Select **"Create API key in new project"** (important!)
5. Copy the key — it looks like: `AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`

> 💡 The free tier gives you **1 million tokens/day** — more than enough for personal use

---

#### Step 4 — Run the application

```bash
python personal_finance_tracker.py
```

On first launch:
- A welcome popup will appear asking for your Gemini API key
- Paste your key and click **💾 Save**
- The app opens with a clean empty dashboard — ready for your data!

---

#### Step 5 — Update API key anytime

If you ever need to change your API key:
```
In the app → ⚙ Settings → Set API Key → paste new key → 💾 Save
```

---

### 🪟 Windows Specific Notes

If `tkinter` is missing (rare):
```bash
# Reinstall Python and make sure to check "tcl/tk and IDLE" during setup
```

If you get a permission error with pip:
```bash
pip install matplotlib requests --user
```

---

### 🍎 Mac Specific Notes

```bash
# If pip is not found, use pip3
pip3 install matplotlib requests

# Run with python3
python3 personal_finance_tracker.py
```

---

### 🐧 Linux Specific Notes

```bash
# Install tkinter separately on Linux
sudo apt-get install python3-tk

# Then install other libraries
pip3 install matplotlib requests

# Run
python3 personal_finance_tracker.py
```

---

### ❓ Common Errors & Fixes

| Error | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: matplotlib` | Library not installed | Run `pip install matplotlib` |
| `ModuleNotFoundError: requests` | Library not installed | Run `pip install requests` |
| `401 Unauthorized` | Wrong API key | Go to Settings → Set API Key |
| `429 Quota Exceeded` | API key has no free quota | Create a new key in a new project |
| `400 Bad Request` | Model not available | App auto-tries fallback models |
| `No module named tkinter` | Tkinter not installed | See platform-specific notes above |

---

---

## 4. 🚀 Future Enhancements

Here are two major upgrades planned for the next version of this app:

---

### 🤖 Enhancement 1 — Upgrade to a Better AI Model

Currently the app uses **Google Gemini 2.5 Flash** (free tier). While it works well, upgrading to a more powerful model will give significantly smarter, deeper, and more accurate financial advice.

#### Recommended Upgrade Options:

| Model | Provider | Why it's Better |
|---|---|---|
| **GPT-4o** | OpenAI | Best reasoning, most accurate financial analysis |
| **Gemini 1.5 Pro** | Google | Much deeper analysis than Flash, still affordable |
| **Claude Sonnet** | Anthropic | Excellent for structured reports and detailed advice |
| **Llama 3.1 70B** | Groq (free) | Fast and powerful, completely free via Groq API |

#### What a better model will improve:
- 🎯 **More accurate advice** — understands complex spending patterns across multiple months
- 📊 **Trend detection** — notices if your expenses are increasing month over month
- 💬 **More natural language** — reads like a real financial advisor, not a chatbot
- 🔍 **Deeper category analysis** — compares your spending to Indian average benchmarks
- 📅 **Multi-month memory** — gives advice based on 3-6 months of data, not just current

#### How to upgrade:
- Switch API endpoint and model name in `personal_finance_tracker.py`
- Get key from the respective provider's website
- Paste new key via ⚙ Settings → Set API Key

---

### 📥 Enhancement 2 — Downloadable Dashboard & Summary

Currently the dashboard and AI advice only appear on screen. The next version will allow you to **export everything as a downloadable PDF or Excel report**.

#### Planned Export Features:

| Export Type | Format | Contents |
|---|---|---|
| 📄 Monthly Summary Report | PDF | Summary cards, all transactions, AI advice |
| 📊 Charts Export | PDF / PNG | All 3 charts saved as high-quality images |
| 📋 Transaction History | Excel (.xlsx) | Full transaction table with filters |
| 🤖 AI Advice Report | PDF | Formatted AI advice with date and summary |
| 📦 Full Export | PDF | Everything combined in one professional report |

#### What the PDF Summary Report will look like:

```
┌─────────────────────────────────────────────┐
│     💰 PERSONAL FINANCE REPORT              │
│     March 2026 — Rahul Sharma               │
├─────────────────────────────────────────────┤
│  Income:   ₹1,00,500                        │
│  Expenses: ₹33,000                          │
│  Savings:  ₹67,500  (67.2% savings rate)   │
├─────────────────────────────────────────────┤
│  [Pie Chart]    [Bar Chart]    [Savings]    │
├─────────────────────────────────────────────┤
│  TRANSACTION HISTORY                        │
│  Date       Category    Amount    Note      │
│  2026-03-01 Salary      ₹85,000  Salary    │
│  ...                                        │
├─────────────────────────────────────────────┤
│  🤖 AI FINANCIAL ADVICE                     │
│  ● Excellent savings rate of 67.2%...       │
│  ● Reduce food spending by ₹1,500...        │
└─────────────────────────────────────────────┘
```


---

## 👤 Author

| Author | GitHub |
|--------|--------|
| **Disha Mohite** | [@dishamohitedev](https://github.com/dishamohitedev) |
| **Atharav Tambe** | [@atharavamoltambe](https://github.com/atharavamoltambe) |
| **Rushikesh Shedage** | [@Rushikesh45-code](https://github.com/Rushikesh45-code) |
