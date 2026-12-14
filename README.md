<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=AI%20Interview%20Preparation%20Assistant&fontSize=38&fontColor=fff&animation=twinkling&fontAlignY=32&desc=AI-Powered%20Technical%20Interview%20Preparation%20Platform&descAlignY=62&descSize=15" width="100%"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&duration=3000&pause=1000&color=70A5FD&center=true&vCenter=true&width=850&lines=Prepare+Smarter+with+AI+%F0%9F%A4%96;Practice+Technical+Interviews+%F0%9F%92%BB;Get+AI-Powered+Feedback+%F0%9F%A7%A0;Improve+Your+Interview+Performance+%F0%9F%9A%80" alt="Typing SVG"/>

<br/><br/>

<a href="https://github.com/gokulraj-ai/ai-interview-preparation-assistant">
<img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<a href="https://github.com/gokulraj-ai">
<img src="https://img.shields.io/badge/Author-Gokulraj%20D-70A5FD?style=for-the-badge&logo=github&logoColor=white"/>
</a>

<img src="https://img.shields.io/github/stars/gokulraj-ai/ai-interview-preparation-assistant?style=for-the-badge&logo=github&color=yellow"/>

<img src="https://img.shields.io/github/forks/gokulraj-ai/ai-interview-preparation-assistant?style=for-the-badge&logo=github&color=70A5FD"/>

<br/><br/>

<img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-Framework-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Google-Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Generative-AI-412991?style=flat-square"/>
<img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat-square"/>

</div>

---



# 🎯 AI Interview Preparation Assistant

> Generate real technical interview questions, answer them, and get instant AI-powered feedback — powered by Google Gemini.

---

## ✨ Features

| Feature | Details |
|---|---|
| **8 Topics** | Python, SQL, OOP, Data Structures, ML, System Design, JavaScript, Django/Flask |
| **3 Difficulty Levels** | Easy · Medium · Hard |
| **AI Question Generation** | Unique, topic-specific questions every time |
| **AI Answer Evaluation** | Score out of 10, verdict, strengths, improvements, ideal answer |
| **Study Tips** | Personalised tip after every evaluation |
| **Session History** | All your past Q&As in one collapsible panel |
| **Clean UI** | Streamlit + custom CSS, dark-mode friendly |

---

## 🗂️ Project Structure

```
ai_interview_prep/
├── app.py                  # Entry point — run this with streamlit
├── requirements.txt        # Python dependencies
├── .env.example            # Template for optional env-based key storage
├── .gitignore
├── README.md
├── assets/
│   └── style.css           # Custom CSS for the UI
└── src/
    ├── __init__.py
    ├── config.py           # Topics, difficulties, score colours
    ├── gemini.py           # Gemini API client (question gen + evaluation)
    ├── session.py          # Streamlit session_state initialiser
    └── ui.py               # All rendering functions (header, sidebar, main)
```

---

## 🚀 Installation & Setup

### 1. Clone or download the project

```bash
git clone https://github.com/<your-username>/ai-interview-prep.git
cd ai-interview-prep
```

### 2. Create and activate a virtual environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Get your free Gemini API key

1. Go to [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API key"** → copy the key

### 5. Run the app

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501** in your browser.

---

## 🔑 API Key Options

**Option A — Enter via the UI (easiest)**
Paste the key in the sidebar text box. It is never stored on disk.

**Option B — Streamlit secrets (recommended for deployment)**
```toml
# .streamlit/secrets.toml
GEMINI_API_KEY = "AIza..."
```

**Option C — `.env` file**
```bash
cp .env.example .env
# Edit .env and add your key
```

---

## 🖥️ Usage

1. Open the app and paste your Gemini API key in the sidebar.
2. Select an **Interview Topic** and **Difficulty**.
3. Click **⚡ Generate Question**.
4. Type your answer in the text area (aim for 50+ words).
5. Click **🧠 Evaluate My Answer**.
6. Read your score, verdict, strengths, improvements, and the ideal answer.
7. Repeat — your history is saved for the session.

---

## 📤 Upload to GitHub

```bash
# Inside the project folder:
git init
git add .
git commit -m "Initial commit: AI Interview Prep Assistant"

# Create a new repo on github.com, then:
git remote add origin https://github.com/<your-username>/ai-interview-prep.git
git branch -M main
git push -u origin main
```

---

## 🛠️ Extending the App

**Add a new topic** — edit `src/config.py`, add an entry to `TOPICS`. Done.

**Change the model** — edit `GEMINI_MODEL` in `src/gemini.py`.

**Adjust scoring prompts** — edit `EVALUATION_PROMPT` in `src/gemini.py`.

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `streamlit` | Web UI framework |
| `google-generativeai` | Official Gemini Python SDK |

---

## 👤 Author

**Gokul Raj D** — B.E. Electronics & Communication Engineering  
MNM Jain Engineering College · GitHub: [gokulrajd1913-pixel](https://github.com/gokulrajd1913-pixel)

---

## 📄 License

MIT — free to use, modify, and distribute.
