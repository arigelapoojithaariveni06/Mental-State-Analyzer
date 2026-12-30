<div align="center">

# 🧠 Mental State Analyzer

**A digital first-aid kit for your mind: check in, see your stress, get support.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-222?logo=javascript)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7)

</div>

## ✨ Features
- 📝 Check in by typing, speaking or selfie
- 📈 Stress score, mood and a mood map over time
- 🎵 Song searches in Indian languages and English
- 🌬️ 5-minute breathing and a short distraction game
- 💬 Supportive chat with simple scripted replies
- 🚨 SOS screen with 112 and Tele-MANAS 14416

## 🔁 How it works
```mermaid
flowchart LR
  A[Check in] --> B[Analyze] --> C[Support] --> A
```

## 🚀 Run locally
```bash
python3 -m http.server 8000
```
Open http://localhost:8000.

## 🔒 Privacy
Mood history stays in your browser. The selfie is analyzed on your device. Voice input uses your browser's speech service, which may send audio online.

## ⚠️ Limitations
Not a medical tool. The score is a simple rule based on your rating, keywords and expression. The chat is scripted, not AI. Crisis keyword detection can miss things.

In an emergency call **112**. For free mental health support in India call **14416**.
