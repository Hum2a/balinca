# Security policy

## Supported versions

Balinca is published from the `master` branch and the hosted demo at [https://balinca.onrender.com/](https://balinca.onrender.com/). Security fixes are applied to `master`. There are no separately maintained older releases.

| Version | Supported |
| --- | --- |
| `master` | Yes |

## Reporting a vulnerability

Please report suspected vulnerabilities privately. Do not open a public GitHub issue for a security report.

Use [GitHub private vulnerability reporting](https://github.com/Hum2a/balinca/security/advisories/new) and include:

- The type of issue and the impact you believe it has
- The files or routes involved
- The configuration needed to reproduce it (Firebase project type, browser)
- Step-by-step reproduction, without live credentials or other people’s data

The maintainer, Humza Butt ([@Hum2a](https://github.com/Hum2a)), aims to acknowledge a report within a few days and will follow up with a fix or a reason the behaviour is accepted. Please give the project a chance to ship a fix before any public write-up.

## What the app already does

These controls live in the repository today. They are client-side and Firebase rules, not a substitute for reviewing a deployment.

- Email, Google, and Apple sign-in through Firebase Authentication (`src/firebase/auth.js`), with a client-side lockout after repeated failures and a 30-minute idle session check.
- Password checks in `src/utils/validation.js` (length and character classes) used by the registration form.
- Firestore and Storage rules that deny by default and scope user documents to the signed-in uid (`firestore.rules`, `storage.rules`).
- A Content Security Policy meta tag and related headers in `public/index.html` and `public/.htaccess`.
- An error boundary (`src/components/ErrorBoundary.js`) and a small security event logger (`src/utils/securityLogger.js`).

Firebase web config is compiled into the client from `REACT_APP_FIREBASE_*`. Treat the API key as an identifier for your Firebase project, lock the project down with Authentication providers, App Check if you enable it, and the rules files. Never commit a filled-in `.env`.

## For contributors

- Keep secrets out of git, issues, and pull requests.
- Validate input that is written to Firestore.
- Run `npm audit` when you add or upgrade dependencies.
- Deploy rules with the Firebase CLI whenever you change `firestore.rules` or `storage.rules`. The static host does not apply those files by itself.
