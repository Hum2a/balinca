# Development

## Requirements

- Node.js 18 or later
- npm
- A Firebase project you can use for Authentication and Firestore

## First run

```bash
git clone https://github.com/Hum2a/balinca.git
cd balinca
npm install
cp .env.example .env
```

Set every `REACT_APP_FIREBASE_*` value from the Firebase console (Project settings → Your apps → SDK setup). Enable the Email/Password provider. Enable Google and Apple only if you want those buttons to succeed.

```bash
npm start
```

The dev server prints a local URL, normally [http://localhost:3000](http://localhost:3000).

If startup throws `Missing required Firebase configuration environment variables`, a name in `.env` is empty or the file was not loaded. Create React App only inlines variables that start with `REACT_APP_` and were present when the dev server started. Restart `npm start` after editing `.env`.

## Commands

| Command | Notes |
| --- | --- |
| `npm start` | Dev server |
| `npm test` | Jest in watch mode. Use `npm test -- --watchAll=false` in CI or one-shot runs |
| `npm run build` | Writes `build/` |

`src/App.test.js` is the Create React App smoke test. Most quiz and simulation behaviour is not covered by automated tests, so click through the route you changed.

## Firebase data the client expects

- `users/{uid}` written by `useAuth` (`email`, `displayName`, `createdAt`, `lastActive`)
- `Stock Market Data/{symbol}` via `saveStockDataToFirestore` / `fetchStockDataFromFirestore`

Deploy `firestore.rules` before you rely on those writes. The default rule denies everything until a more specific match allows it.

## Conventions

- Add a screen by creating the component and registering a `Route` in `src/components/Navigation.js`. Update `public/sitemap.xml` if the route should be indexed.
- Keep styles in the CSS file next to the component.
- Do not commit `.env`, service-account JSON, or the `build/` directory (already gitignored).

## Editor

`.editorconfig` sets UTF-8, LF, and two-space indentation for new edits.
