# TRENCHEZ — Trading Journal

A lightweight, single-file trading journal with performance dashboards, an interactive trade calendar, analytics, CSV/JSON import and export, and an AI coach powered by OpenRouter.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or serve this folder from a local/static web server.
3. Add your OpenRouter API key in **Settings** to use the AI coach.

## Features

- Record, edit, filter, and delete trades.
- Review equity, daily P&L, calendar, and performance analytics.
- Import and export journal backups (JSON) and trade data (CSV).
- AI coach can analyse the journal and apply supported trade actions.
- Voice dictation button beside the AI chat input (browser speech-recognition support and microphone permission required).
- Journal data and settings are stored in the browser's local storage.

## Important data and privacy notes

- **Your journal is stored locally in the browser.** It is not automatically synced between devices or collaborators. Export a JSON backup before clearing browser data or changing devices.
- The AI coach sends the journal context and your prompt to OpenRouter when you use it. You provide and manage your own API key in Settings.
- Do not enter API keys into a public issue or commit them to this repository. The app stores the key in local browser storage.
- Microphone dictation depends on browser and operating-system permissions. Some browsers require an online speech-recognition service; offline recognition is not universally available.

## Collaborating

Share this public repository with collaborators. They can review the source, clone it, or download `index.html`. Each person's journal data remains separate in their own browser.

## License

No license has been added. All rights remain with the repository owner unless a license is added explicitly.
