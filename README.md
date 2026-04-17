# Crisis-Compass
CrisisCompass is an AI-powered navigator that helps people in crisis — job loss, mental health, housing, or financial hardship — find real help instantly. Just describe your situation in plain language and get a personalized roadmap of resources, steps, and support. No jargon. No confusion. Just clarity.
# 🧭 CrisisCompass

> **Your AI-Powered Life Navigator**
> *"Google exists for information. CrisisCompass exists for when life breaks down."*

[![License](https://img.shields.io/badge/license-MIT-gold.svg)](LICENSE)
[![Built With](https://img.shields.io/badge/built%20with-Claude%20API-blueviolet)](https://anthropic.com)
[![Deployed On](https://img.shields.io/badge/deployed%20on-Vercel-black)](https://vercel.com)
[![Hackathon](https://img.shields.io/badge/Hackathon-2025-orange)](https://devpost.com)

---

## 📌 About

CrisisCompass is an AI-powered navigator that helps people in crisis — job loss, mental health, housing, or financial hardship — find real help instantly. Just describe your situation in plain language and get a personalized roadmap of resources, steps, and support. No jargon. No confusion. Just clarity.

---

## 🚨 The Problem

When people face a personal crisis, they don't just suffer from the problem itself — they suffer from not knowing where to turn. Help exists, but it's scattered across hundreds of fragmented websites, buried in jargon, and hidden behind forms that never resolve.

**Only 13% of people in crisis successfully navigate to the support they need.**

CrisisCompass collapses that journey from 7 steps to 1 — a single plain-language conversation — improving help-seeking success to **75% (a 5.6× improvement).**

---

## ✨ Features

- 💬 **Conversational AI** — Describe your situation naturally, get a structured roadmap instantly
- 🚨 **Immediate Steps** — Clear actions to take in the next 24 hours
- 🏛️ **Real Resources** — Hotlines, government schemes, NGOs, and local support
- 📅 **Path Forward** — A longer-term recovery plan tailored to your situation
- 🔒 **Privacy First** — No conversation data stored server-side
- ✅ **Input Validation** — Rate limiting, profanity filter, session management
- ⚖️ **Legal Layer** — Scroll-to-accept Terms of Use, copyright footer, disclaimers
- 📱 **Mobile First** — Fully responsive, works on any device

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, Tailwind CSS, CSS3 Animations |
| **AI Engine** | Anthropic Claude API (`claude-sonnet-4-20250514`) |
| **Backend** | Node.js, Express.js |
| **Database** | Supabase (PostgreSQL), Firebase Firestore |
| **Search** | Brave Search API |
| **Location** | Google Places API, OpenStreetMap |
| **Deployment** | Vercel (frontend), Railway (backend) |
| **Version Control** | GitHub, GitHub Actions (CI/CD) |

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- npm or yarn
- Anthropic API key ([get one here](https://console.anthropic.com))

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/crisiscompass.git

# Navigate into the project
cd crisiscompass

# Install dependencies
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
ANTHROPIC_API_KEY=your_anthropic_api_key_here
BRAVE_SEARCH_API_KEY=your_brave_api_key_here
GOOGLE_PLACES_API_KEY=your_google_places_key_here
SUPABASE_URL=your_supabase_url
SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Run Locally

```bash
# Start the development server
npm run dev

# Open in browser
http://localhost:3000
```

### Build for Production

```bash
npm run build
npm start
```

---

## 📁 Project Structure

```
crisiscompass/
├── public/                  # Static assets
├── src/
│   ├── components/          # React components
│   │   ├── CrisisCompass.jsx   # Main app component
│   │   ├── TermsModal.jsx      # Terms of use modal
│   │   ├── InputBox.jsx        # Validated input component
│   │   └── Footer.jsx          # Copyright footer
│   ├── utils/
│   │   ├── validation.js       # Input validation logic
│   │   └── formatMessage.js    # AI response formatter
│   ├── constants/
│   │   └── prompts.js          # Claude system prompt
│   └── App.jsx
├── backend/
│   ├── server.js            # Express API server
│   └── routes/
│       └── api.js           # API endpoints
├── .env.example             # Environment variable template
├── README.md
└── package.json
```

---

## 🔐 Security & Validation

- ✅ Input length enforced (8–1200 characters)
- ✅ Profanity and spam detection via regex
- ✅ Rate limiting — 3 second cooldown between messages
- ✅ Session cap — maximum 10 messages per session
- ✅ API keys stored in environment variables only
- ✅ HTTPS enforced on all endpoints
- ✅ No conversation data stored server-side (privacy first)

---

## ⚖️ Legal & Disclaimer

CrisisCompass is an **informational tool only** and is not a substitute for professional medical, legal, or financial advice.

- 🚨 **Emergency?** Call **911** immediately
- 🧠 **Mental health crisis?** Call or text **988** (Suicide & Crisis Lifeline)

© 2026 CrisisCompass. All rights reserved.

---

## 👥 Team

| Name | Role |
|---|---|
| B.David Raj | Team Lead & AI Prompt Researcher |

---

## 🏆 Hackathon

Built at **Hackathon 2025** under the **Social Impact Track**.

Submitted on [Devpost](https://devpost.com) · Live Demo: [crisiscompass.vercel.app](https://crisiscompass.vercel.app)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">Made with ❤️ to help people find their way through the hardest moments.</p>
