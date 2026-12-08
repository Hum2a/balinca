# Architecture

Balinca is a Create React App single-page application. There is no custom Node server in this repository. Firebase is the backend.

## Runtime

`src/index.js` mounts `App`. `App` wraps the tree in `ErrorBoundary` and renders `Navigation`, which owns the React Router table:

| Path | Screen | Module |
| --- | --- | --- |
| `/` | Sign-in and registration | `src/pages/Homepage.js` |
| `/quiz-landing` | Intro and team names | `src/quiz/QuizLandingPage.js` |
| `/quiz` | Ten questions, team scores in the query string | `src/quiz/FinancialQuiz.js` |
| `/sim-setup` | Simulation setup after the quiz | `src/quiz/sim/SimSetup.js` |
| `/group-creation` | Group setup | `src/simulation/scripts/GroupCreation.js` |
| `/simulation` | Round-by-round simulation and spreadsheet controls | `src/simulation/scripts/Simulation.js` |
| `/results` | Ranked team results | `src/simulation/scripts/ResultsScreen.js` |

Anything else redirects to `/`.

Team names travel from the landing page to the quiz as a `teams` query parameter. Later screens keep that team state as the player moves into the simulation.

## Firebase

`src/firebase/initFirebase.js` initialises the Firebase app, Analytics, Auth (local persistence), and Firestore. It throws on startup if any required `REACT_APP_FIREBASE_*` variable is missing. Helpers in that file read and write a `Stock Market Data` collection.

`src/firebase/auth.js` exports `useAuth`:

- Email and password sign-in and registration
- Google and Apple popup providers
- A client-side counter that locks sign-in after five failures for 15 minutes
- A Firestore `users/{uid}` document with `lastActive`, checked about once a minute and signed out after 30 minutes of inactivity

`Homepage` does not auto-redirect a returning user. `ENABLE_AUTO_LOGIN` in `src/pages/Homepage.js` is `false`, so a signed-in visitor still sees the home screen until they continue.

## Quiz and simulation

Questions live in `src/quiz/questions/Question0.js` through `Question9.js`, each with a CSS file under `questions/styles/`. Explanations can be shown or hidden per question. `src/quiz/widgets/InvestmentCalculator.js` projects compound growth and draws it with Chart.js.

Simulation controls (`src/simulation/scripts/SimulationControls.js`) use SheetJS to work with spreadsheets. Results sort teams by points and assign the same rank when scores tie.

## Security boundaries

- Browser code can be read by anyone who loads the site. Do not put secrets in `REACT_APP_*` values beyond the Firebase web config, which is designed to be public and constrained by rules.
- `firestore.rules` denies all documents by default, then allows a signed-in user to access `users/{uid}` (and nested docs) and `userProfiles/{userId}`.
- `storage.rules` is the matching Storage policy and must be deployed separately.
- `public/index.html` sets a Content Security Policy. `public/.htaccess` adds cache and security headers for Apache. Render, the current demo host, does not apply `.htaccess`.

## Static hosting

`public/_redirects` rewrites `/*` to `/index.html` with status 200 so deep links work on hosts that honour that file. `public/manifest.json` names the installable app “Balinca Financial Quiz”.
