<div align="center">

# 🧠 Mental State Analyzer

**A digital first-aid kit for your mind: check in, see your stress, get support.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6)
![JavaScript](https://img.shields.io/badge/JavaScript-222?logo=javascript)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7)
![No backend](https://img.shields.io/badge/Backend-none-0f6b5c)

[Features](#-features) • [Architecture](#-architecture) • [Scoring](#-how-the-stress-score-works) • [Setup](#-getting-started) • [Roadmap](#-roadmap)

</div>

> [!IMPORTANT]
> This is not a medical tool or a therapist. In an emergency in India call **112**. For free mental health support call Tele-MANAS on **14416**.

## 🎯 The problem
When stress hits, many people have no simple way to track it or calm down. This app puts both on one page.

## ✨ Features
| Feature | What it does |
|---|---|
| 📝 Check-in | Text, voice or selfie, plus a 1 to 10 stress rating |
| 📊 Mood map | Graphs your last 20 check-ins |
| 🎵 Local vibes | YouTube song searches in Hindi, Tamil, Telugu, Kannada, Malayalam or English |
| 🌬️ Breathing | Guided 5-minute session |
| 🎮 Distraction | 20-second tap-the-dot game |
| 💬 Chat | Scripted replies that recall earlier topics until refresh |
| 🚨 SOS | Full-screen breathing guidance and helpline numbers |

## 🏗 Architecture
```mermaid
flowchart TD
  T[Text] --> S[Scoring rules]
  V[Voice: Web Speech API] --> T
  F[Selfie: MediaPipe] --> S
  R[Self rating] --> S
  S --> M[Mood and score]
  M --> H[(localStorage)] --> G[Mood map]
  M --> Y[Song search]
  T --> C{Crisis phrase?}
  C -- yes --> X[SOS screen]
```

## 🧮 How the stress score works
| Signal | Effect |
|---|---|
| Self rating | rating × 10 (starting value) |
| Stress or sadness words | +10 |
| Positive words | −10 |
| Frown in selfie | +5 |
| Smile in selfie | −5 |

The score is limited to 0–100. Sadness words give **Sad**. Otherwise, 60 or above is **Stressed**, positive words or a smile give **Happy**, and anything else is **Calm**.

## 🚀 Getting started
```bash
git clone https://github.com/<your-username>/mental-state-analyzer.git
cd mental-state-analyzer
python3 -m http.server 8000
```
Open http://localhost:8000. Selfie analysis needs internet to load the model.

**Deploy:** Settings → Pages → Deploy from a branch → `main`, `/ (root)`.

## 📁 Structure
```
mental-state-analyzer/
├── index.html   # interface, styles and logic
└── README.md
```

## 🔒 Privacy
- Scores and moods are saved only in your browser and can be deleted with one button.
- The selfie is analyzed on your device.
- Voice input may send audio to your browser's speech service.

## ⚠️ Limitations
- The score is a simple rule, not a validated or trained model.
- Expression detection is rough and doesn't show how someone really feels.
- Crisis phrase detection is limited and can miss things.
- Browser support for voice input varies.

## 🗺 Roadmap
- [ ] AI chat through a secure backend
- [ ] More Indian languages in the interface
- [ ] Export mood history
- [ ] Offline support
