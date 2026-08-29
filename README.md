# CareerPilot AI — Gemini Canvas Export

This package is a runnable Vite/React wrapper around the CareerPilot AI code provided by Gemini Canvas.

## Features

- Personalized career dashboard
- AI career analysis
- Career roadmap
- Skill-gap analyzer
- Project recommendations
- Weekly learning plan
- AI career assistant
- Student profile editor
- Gemini API-key entry in the UI

## Run locally

```bash
npm install
npm run dev
```

Then open the local Vite URL shown in the terminal.

## Build

```bash
npm run build
```

## Deploy to Cloud Run

This repository includes a Dockerfile and nginx configuration:

```bash
gcloud run deploy careerpilot-ai --source . --region us-central1 --allow-unauthenticated
```

## Important security note

The Gemini Canvas source currently sends the Gemini API key from the browser directly to the Gemini API. The key is held in browser memory for the session, but this is **not the same as a server-side secret**.

For a production/hackathon submission that requires secure API-key handling, move Gemini calls to a server-side Cloud Run endpoint and store the secret in Google Secret Manager. Also add real Firebase Authentication and Firestore persistence if those services are required by the submission.

Do not commit API keys, Firebase private credentials, or service-account JSON files to GitHub.

## Source

The main application code is preserved as `src/App.tsx`.
