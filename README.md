# Iqrah

Urdu text to speech. Type in Urdu or Roman Urdu and listen to it.

This repo is the web app. The speech models run separately on Hugging Face Spaces and the app calls them.

## The models

| Model | Training data | Notes |
|---|---|---|
| Standard | 17K samples | No phonemes |
| Phoneme | 120K samples | Split by word, which did not work well |
| Character phoneme | 50K samples | Split by character |

The phoneme model had the most data and still came out worse, because it learned whole words instead of sounds. We kept it in the app so the difference can be heard.

## Built with

Next.js, React, TypeScript and Tailwind CSS. Groq converts Roman Urdu to Urdu script.

## Setup

You need Node.js 20 or newer and a Groq API key.

```bash
git clone https://github.com/mohid-mughal/iqrah-urdu-tts.git
cd iqrah-urdu-tts
npm install
```

Create `.env.local`:

```
GROQ_API_KEY=your_key
NEXT_PUBLIC_RATE_LIMIT_PER_MINUTE=5
NEXT_PUBLIC_RATE_LIMIT_PER_HOUR=24
NEXT_PUBLIC_RATE_LIMIT_PER_DAY=60
```

Then run:

```bash
npm run dev
```

Open `http://localhost:3000`. The first request can be slow if the model Space is asleep.

## Tests

```bash
npm test
```

## Team

M. Mohid Mughal, Ahmed Javed, Abdul Rehman and Daniyal Munib, NUST.

MIT License.
