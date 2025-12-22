# LocalBiz-AI
# 🤖 LocalBiz-AI  
### Offline AI Marketing Assistant for Local Businesses

LocalBiz-AI is a simple MVP (Minimum Viable Product) that helps local businesses generate marketing content using Artificial Intelligence.  
The system works completely **offline** using a **local Large Language Model (LLM)** through **Ollama**, ensuring privacy and zero API cost.

This project is developed as part of a **BCA 1st Year AI/ML Mini Project**.

---

## 🎯 Project Objective

- To build an offline AI assistant for local businesses
- To generate marketing content such as ads, captions, and promotions
- To demonstrate AI + ML concepts using open-source tools
- To avoid paid APIs and cloud dependency
- To provide multilingual and voice-based input support

---

## 🧠 Problem Statement

Small and local businesses often struggle to create professional marketing content.  
Most AI tools available online require internet access and paid APIs, which are not affordable for small vendors.

---

## 💡 Proposed Solution

LocalBiz-AI solves this problem by using a **local AI model** that runs entirely on the user’s system.  
It allows users to input their requirements using **text or voice** and generates high-quality marketing content in multiple languages.

---

## ✨ Key Features

- ✔ Offline AI content generation
- ✔ Local LLM using Ollama (Mistral model)
- ✔ Voice-to-Text input support
- ✔ Multi-language content generation
- ✔ Login & Signup system
- ✔ Clean and interactive UI
- ✔ Download generated content
- ✔ Data privacy (no cloud usage)

---

## 🛠️ Technologies Used

- **Python**
- **Ollama (Local LLM)**
- **Flask** – Backend API
- **Streamlit** – Frontend UI
- **SQLite** – Local database
- **Faster-Whisper** – Speech-to-Text
- **HTML & CSS** (via Streamlit)

---

## 🧩 System Architecture

1. User interacts with the Streamlit frontend  
2. Frontend sends prompt to Flask backend  
3. Backend communicates with Ollama local LLM  
4. AI generates response offline  
5. Output is displayed to the user  
6. Prompts and responses are stored locally in SQLite  

---

## 📁 Project Structure
LocalBiz-AI/
│
├── backend/
│   ├── app.py
│   ├── database.py
│
├── frontend/
│   └── streamlit_app.py
│
├── prompts/
│   └── sample_prompts.md
│
├── docs/
│   └── project_proposal.md
│
├── README.md
└── requirements.txt


## ▶️ How to Run the Project

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt

### Step 2: Install Ollama and Start Ollama
```bash
ollama run mistral

###Step 3 : Run Backend
```bash
python app.py


Backend will start at:http://localhost:5000

###Step 4: Run Frontend
streamlit run streamlit_app.py

Application browser : http://localhost:8501

🧪 Expected Output
User logs in or signs up
User provides text or voice input
AI generates marketing content
Output is shown on screen
User can download generated content

🚀 Future Scope
Improve speech recognition accuracy
Add chat history dashboard
Add admin analytics panel
Convert into desktop/mobile application
Support more Indian languages
Improve UI animations and themes


👥 Team Members
Member 1 – Backend & LLM Integration
Member 2 – Frontend & UI Design
Member 3 – Documentation & Testing 


