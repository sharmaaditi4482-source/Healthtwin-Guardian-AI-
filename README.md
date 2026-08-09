<div align="center">

# 🛡️ HealthTwin Guardian AI
### Your Proactive, Multilingual Digital Health Shield

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?logo=google)](https://ai.google.dev/)
[![Groq](https://img.shields.io/badge/Groq-Llama%203.3%20%7C%20Whisper-F55036)](https://groq.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-TTS-412991?logo=openai&logoColor=white)](https://openai.com/)
[![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF?logo=clerk&logoColor=white)](https://clerk.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#-license)

**AI for Bharat Hackathon** · Track: *Rural Healthcare Access (Diagnostics & Telemedicine Tools)*

[Features](#-key-features) · [Tech Stack](#️-tech-stack) · [Setup](#️-setup--installation) · [Roadmap](#-future-roadmap)

</div>

---

## 📖 Overview

**HealthTwin Guardian AI** is a state-of-the-art, personalized AI digital health twin designed to continuously **monitor, advise, and protect** patients. It tackles two of the most critical — and most overlooked — problems in everyday healthcare:

| Problem | Why it matters |
|---|---|
| 💊 **Accidental drug & allergy conflicts** | Patients unknowingly combine OTC medicines, foods, or supplements with active prescriptions or allergies — often with no pharmacist nearby to catch it. |
| 🗣️ **Complex medical language barriers** | Dense clinical jargon and English-only interfaces shut out rural, elderly, and low-literacy patients from understanding their own care. |

HealthTwin closes that gap with a profile-aware AI safety net that speaks the patient's language — literally.

---

## 🚀 Key Features
### 1. 💬 Profile-Aware AI Assistant
- **Contextual Healthcare** — the assistant always knows the user's active health profile: current medications, existing conditions, and allergies.
- **Proactive Warning Engine** — if a question touches a symptom or medication that could conflict with the user's profile, it's flagged immediately, before harm occurs.
- **Flexible API Routing** — a secure backend router intelligently dispatches requests across **Google Gemini**, **Groq Llama 3.3**, and **OpenRouter** APIs.

### 2. 📸 Live AI Medicine Image Scanner *(Gemini Vision)*
- **Real-time OCR & Analysis** — snap or upload a photo of any medicine bottle or strip.
- **Ingredient & Dosage Extraction** — pulls out active ingredients, drug class, standard dosage, and side effects in seconds.
- **Automatic Conflict Detection** — cross-references scanned ingredients against the user's allergies and medications, surfacing a bold red/amber **"CRITICAL PROFILE CONFLICT DETECTED"** banner the moment a risk is found.

### 3. 🌐 Multilingual Translation & Speech Input/Output
- **9 Languages Supported** — English, Hindi, Telugu, Tamil, Kannada, Marathi, Bengali, Spanish, and Arabic.
- **Voice Input (Speech-to-Text)** — high-speed transcription via **Groq Whisper API** (`whisper-large-v3-turbo`), captured directly from the browser.
- **Premium Voice Output (Text-to-Speech)** — AI responses and regional translations are spoken back in ultra-realistic human voice using **OpenAI TTS** (`tts-1`, `shimmer` voice) — built for elderly and low-literacy users.

### 4. 🩺 AI Symptom Analyzer & Smart Appointments
- **Plain-Language Triage** — describe symptoms in everyday language; Gemini analyzes severity and urgency.
- **Specialist Recommendation** — automatically suggests the right type of specialist for the reported symptoms.
- **One-Click Booking** — books an AI-recommended appointment at the nearest capable hospital in a single tap.

### 5. 🆘 Emergency SOS + Digital Health Card
- **One-Tap SOS** — a single tap triggers Gemini-generated first-aid steps based on the user's live vitals.
- **Nearest Hospital Routing** — instantly routes the user to the nearest capable hospital.
- **Scannable Emergency Health Card** — shares a quick-access digital health card with critical info for first responders.

### 6. 🫀 Interactive Digital Twin
- **Clickable Organ Map** — visual map of brain, heart, lungs, liver, and kidneys.
- **Live AI Risk Gauges** — real-time risk indicators for dehydration, stress, blood-pressure spikes, and diabetes.

### 7. 👨‍👩‍👧 Family Guardian Dashboard
- **Remote Monitoring** — family members can monitor elderly parents' health remotely.
- **Missed-Dose Alerts** — automatic SMS alerts dispatched when a scheduled dose is missed.

### 8. 📅 Health Time Machine
- **140-Day Wellness Grid** — a GitHub-style contribution grid tracking daily wellness over time.
- **Lifestyle Simulator** — projects future cardiovascular and metabolic outcomes based on current habits.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router), TailwindCSS, Framer Motion — premium glassmorphic micro-animations |
| **Authentication** | Clerk Authentication — secure sign-in/up and profile setup |
| **Vision & Image Processing** | Google Gemini 2.5 Flash API |
| **Text Synthesis & Translation** | Google Gemini 2.5 Flash / Groq Llama 3.3 |
| **Voice Transcription (STT)** | Groq Whisper API |
| **Vocal Synthesis (TTS)** | OpenAI TTS API |

---

## ⚙️ Setup & Installation

### 1. Clone & Navigate
```bash
git clone https://github.com/sharmaaditi4482-source/Health-Twin-AI.git
cd Health-Twin-AI
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Configuration
Create a `.env.local` file at the root of the project:

```env
# Google Gemini API Key
GEMINI_API_KEY=your_gemini_api_key

# OpenAI API Key (For TTS Audio)
OPENAI_API_KEY=your_openai_api_key

# Groq API Key (For Whisper Speech-to-Text)
GROQ_API_KEY=your_groq_api_key

# Clerk Authentication Keys
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
```

### 4. Live URL

https://health-twin-guardian-ai-teja.vercel.app/

## 🔮 Future Roadmap

- ⌚ **Smart Wearable Syncing** — sync live vitals (heart rate, HRV, glucose) directly into the Digital Twin.
- 🏥 **Clinic Portal** — let healthcare providers push prescriptions directly into a patient's HealthTwin account.
- 📡 **Offline Emergency SOS** — on-device models to diagnose symptoms and locate the nearest hospital even without network access.

---

## 🏆 Why HealthTwin Guardian AI

- ✅ Catches drug-conflict emergencies **before** they happen — no doctor required on hand.
- ✅ Removes language and literacy barriers with voice-first support in **9 languages**.
- ✅ Built for the people rural healthcare access must serve first: elderly, low-literacy, and non-English-speaking patients.
- ✅ Designed to work toward **offline-first** emergency support for low-connectivity areas.

---

## 📄 License

This project is licensed under the **MIT License**.

<div align="center">

</div>
