# Navarathiri Voice AI

> A devotional voice assistant for Navarathiri 9 Days, Sundarakanda, Ramayana, Mahabharata, and Bhagavad Gita with natural Tamil and English Neural AI Speech.

**Live Deployment:** [https://navarathiri-ai-chatbot.vercel.app](https://navarathiri-ai-chatbot.vercel.app)

## Features

- **Devotional Sanctum UI**: Garbhagriha-inspired visual design with gold accents, Kolam motifs, and ambient Diya animations.
- **Tamil & English Neural Voice**: Microsoft Edge Neural TTS (`ta-IN-PallaviNeural`, `ta-IN-ValluvarNeural`, `ta-LK-SaranyaNeural`) with Google TTS fallback.
- **Interactive Voice Selector**: Switch between voices in real time.
- **Gemini AI Knowledge Engine**: Multilingual Q&A grounded in Vedic epics and devotional lore.
- **Unified Vercel Deployment**: Single-deployment `vercel.json` + `api/index.js` serverless setup.

## Tech Stack

- **Frontend**: React 19, Vite, CSS3
- **Backend**: Node.js, Express, Google GenAI SDK
- **Speech Synthesis**: `msedge-tts` & Google TTS fallback
- **Deployment**: Vercel

## Getting Started

```bash
git clone https://github.com/krishna-tech1/navarathiri-ai-chatbot.git
cd navarathiri-ai-chatbot
npm install
cp .env.example .env   # add GEMINI_API_KEY
npm run dev
```

## License

Licensed under the [MIT License](./LICENSE).
