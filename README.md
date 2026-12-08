# Balinca

**A classroom financial-literacy game: team quizzes, scored explanations, and a guided investment simulation.**

[![Live demo](https://img.shields.io/badge/demo-balinca.onrender.com-0b6e4f)](https://balinca.onrender.com/)
[![React](https://img.shields.io/badge/React-19-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![Firebase](https://img.shields.io/badge/Firebase-11-039BE5?logo=firebase&logoColor=white)](https://firebase.google.com/)
[![Licence](https://img.shields.io/badge/licence-MIT-blue)](LICENSE)

Balinca (the Balinca Financial Quiz) is a single-page web app for teaching personal finance in a group. Players sign in, name their teams, work through ten quiz questions with explanations, then move into a portfolio simulation that charts results and can export a spreadsheet.

The public demo is at [https://balinca.onrender.com/](https://balinca.onrender.com/).

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Contact](#contact)

## Features

- **Sign-in and registration** with email and password, plus Google and Apple popups through Firebase Authentication. Failed sign-ins are rate-limited in the client, and idle sessions expire after 30 minutes.
- **Team quiz.** The landing page collects team names and starts a ten-question financial game (credit, savings, loans, investments, and related topics). Answers show points and a toggle for the explanation.
- **Investment calculator.** A Chart.js line chart projects growth from an initial amount, monthly contribution, period, and rate.
- **Simulation.** After the quiz, teams set up a simulation, record rounds, and see a ranked results screen (ties share a rank). Controls can read and write workbooks with SheetJS (`xlsx`).
- **Installable shell.** `public/manifest.json` and icons support adding Balinca to a device home screen. Client routes fall back to `index.html` via `public/_redirects` and `public/.htaccess`.
- **Firestore rules.** `firestore.rules` and `storage.rules` default to deny, then allow a signed-in user to read and write their own profile documents.

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 19, Create React App (`react-scripts` 5) |
| Routing | React Router 7 |
| Auth and data | Firebase Authentication, Cloud Firestore, Analytics |
| Charts | Chart.js 4 |
| Spreadsheets | SheetJS (`xlsx`) |
| Icons | `react-icons` and PNG assets under `src/assets/icons` |
| Styling | Component CSS (no CSS framework) |

## Getting started

### Prerequisites

- Node.js 18 or later and npm
- A Firebase project with Authentication (Email/Password, and Google or Apple if you use those buttons) and Cloud Firestore

### Install

```bash
git clone https://github.com/Hum2a/balinca.git
cd balinca
npm install
```

### Environment variables

Copy the example file and fill in your own Firebase web app config. Do not commit `.env`.

```bash
cp .env.example .env
```

The app reads these variables in `src/firebase/initFirebase.js` and refuses to start if any are missing:

| Variable | Purpose |
| --- | --- |
| `REACT_APP_FIREBASE_API_KEY` | Firebase web API key |
| `REACT_APP_FIREBASE_AUTH_DOMAIN` | Auth domain (`your-project.firebaseapp.com`) |
| `REACT_APP_FIREBASE_PROJECT_ID` | Firebase project id |
| `REACT_APP_FIREBASE_STORAGE_BUCKET` | Storage bucket |
| `REACT_APP_FIREBASE_MESSAGING_SENDER_ID` | Cloud Messaging sender id |
| `REACT_APP_FIREBASE_APP_ID` | Firebase app id |
| `REACT_APP_FIREBASE_MEASUREMENT_ID` | Google Analytics measurement id |

`.env.example` also lists app name, feature flags, quiz limits, and third-party API placeholders. Those names are templates for local notes. The current source does not read them; only the Firebase variables above are required.

### Run

```bash
npm start
```

Create React App serves the app at [http://localhost:3000](http://localhost:3000).

Typical path through the product:

1. Open `/` and register or sign in.
2. Open `/quiz-landing`, name one or more teams, and start the game.
3. Answer questions on `/quiz`. The investment calculator is available from the quiz flow.
4. Continue through `/sim-setup` and `/group-creation` into `/simulation`.
5. Finish on `/results`, which ranks teams by points.

Unknown paths redirect to `/`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Development server with hot reload |
| `npm test` | Jest via Create React App (watch mode) |
| `npm run build` | Production bundle in `build/` |
| `npm run eject` | Copies Create React App config into the repo. One-way; avoid unless you intend to own the toolchain |

There is no custom lint script. ESLint uses the `react-app` config declared in `package.json`.

## Project structure

```text
public/                 Static host files, PWA manifest, SPA redirects, SEO files
src/
  auth/                 Login and Register forms
  components/           Navigation (routes) and error boundary
  firebase/             Firebase init and the useAuth hook
  pages/                Homepage
  quiz/                 Landing page, quiz runner, question components, calculator
  simulation/scripts/   Group setup, simulation, controls, results
  utils/                Validation, client encryption helper, security event log
firestore.rules         Firestore security rules (deploy separately)
storage.rules           Cloud Storage security rules (deploy separately)
```

Further notes live in [docs/architecture.md](docs/architecture.md), [docs/development.md](docs/development.md), and [docs/deployment.md](docs/deployment.md).

## Deployment

`npm run build` produces a static `build/` directory. The hosted demo is a Render web service at [https://balinca.onrender.com/](https://balinca.onrender.com/). `public/_redirects` (Netlify-style) and `public/.htaccess` (Apache) both rewrite client routes to `index.html` so a refresh on `/quiz` still loads the app.

Firebase config is compile-time: set the `REACT_APP_FIREBASE_*` variables in the host’s environment before the production build. Deploy `firestore.rules` and `storage.rules` with the Firebase CLI to the same project. See [docs/deployment.md](docs/deployment.md).

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Report security issues privately as described in [SECURITY.md](SECURITY.md).

## Licence

This project is licensed under the MIT License. See [LICENSE](LICENSE).

## Contact

Humza Butt — [GitHub @Hum2a](https://github.com/Hum2a). Questions and bug reports: [GitHub Issues](https://github.com/Hum2a/balinca/issues). Support options are listed in [SUPPORT.md](SUPPORT.md).
