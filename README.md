# PillPing: CareCircle — Senior Medication & Caregiver Sync

Full-stack web application built with **Node.js**, **Express**, and modular **HTML / CSS / JavaScript**, with JSON file persistence (`data/state.json`), server-side validation, and automated API tests (`node:test`).

## Project Structure

- `server.js` — Express server entry point, static file serving, and error handling
- `routes/api.js` — REST API endpoints (`/api/health`, `/api/state`, `/api/patients`, `/api/patients/:patientId/medications`, `/api/alerts`)
- `data/store.js` — Persistent JSON storage with atomic writes and payload validation
- `data/seedData.js` — Initial demo patient, medication, adherence, and alert dataset
- `public/index.html` — Semantic markup for Senior View & Caregiver Portal
- `public/css/styles.css` — Modular stylesheet extracted from inline styles
- `public/js/app.js` — Frontend state management, SpeechSynthesis accessibility reminders, and backend API synchronization
- `tests/api.test.js` — Automated integration tests covering validation, state persistence, medications, and alerts

## Setup & Run

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## Run Automated Tests

```bash
npm test
```
