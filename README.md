# 🎧 Generative AI Voice Call Guard
### Deepfake Voice Detection System using Artificial Intelligence

A smart AI-powered system that detects whether a voice is *REAL* or *AI-generated*, helping users stay protected from deepfake scam calls and voice spoofing attacks.

---

## 🚀 Features
- 🎙 Detect *AI-generated* vs *Real human voice*
- 📁 Upload audio (WAV / MP3)
- ⚡ Instant analysis with probability score
- 🧠 Deep learning audio classifier
- 🌐 FastAPI backend + HTML/CSS/JS frontend
- 📊 Clear output to enhance call security

---

## 🧠 How It Works
1. User uploads an audio file  
2. System converts it to *Mel Spectrogram*
3. Deep learning model analyzes frequency patterns
4. AI predicts whether the audio is:
   - ✔ Real human voice  
   - ❌ AI-generated voice  

---

## 🛠 Tech Stack

### Backend
- Python  
- FastAPI  
- PyTorch  
- Torchaudio  
- NumPy  

### Frontend
- HTML  
- CSS  
- JavaScript  

---

## 📂 Project Structure
\\\`
GENERATIVE_AI_CALL_GUARD/
│
├── backend/
│   ├── ai_model.py
│   ├── utils.py
│   ├── main.py
│   ├── test_run.py
│   ├── requirements.txt
│   └── uploads/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
│
├── .gitignore
└── README.md
\\\`

---

## ▶ How to Run

### 1. Install dependencies
\\\`
pip install -r backend/requirements.txt
\\\`

### 2. Start backend
\\\`
uvicorn backend.main:app --reload
\\\`

### 3. Open frontend
Open:
\\\`
frontend/index.html
\\\`

---

## 🧪 Model Overview
- Converts raw audio → mel spectrogram  
- Extracts high-level acoustic features  
- Classifies audio using a deepfake-detection model  
- Outputs probability of Real vs AI  

---

## 🌟 Future Enhancements
- 📞 Real-time detection on phone calls
- 📱 Mobile application
- 🔊 Larger dataset training
- 💬 Alert system for suspicious calls
- 🧩 Multi-language support

---

## 👨‍💻 Author
### *AV Nithin Reddy*
Generative AI • Deep Learning • ML Engineer

---