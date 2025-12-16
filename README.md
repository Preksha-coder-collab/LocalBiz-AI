# LocalBiz-AI

An offline AI assistant for small businesses using a local open-source LLM.

---

## 🔹 Project Overview
LocalBiz AI helps users generate:
- Bill messages
- Product descriptions
- Business replies
- Daily notes

The application works fully offline using a local LLM.

---

## 🔹 Features
- Offline AI text generation
- Open-source local LLM
- Simple user interface
- Local database storage
- Executable desktop app

---

## 🔹 Tech Stack
- Python
- Flask
- SQLite
- Ollama (Mistral / Phi-2)
- HTML, CSS, JavaScript

---

## 🔹 Architecture
Frontend → Backend → Local LLM → Database

---

## 🔹 Setup Instructions (IMPORTANT)

### 1️⃣ Install Python
Download from: https://www.python.org  
(Check “Add Python to PATH”)

---

### 2️⃣ Install Ollama
Download from: https://ollama.com

Pull the model:
```bash
ollama pull mistral

##3️⃣ Backend Setup

cd backend
pip install -r requirements.txt
python app.py


---

4️⃣ Run Frontend

Open frontend/index.html in browser
