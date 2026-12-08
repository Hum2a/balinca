# Deployment

Balinca ships as a static Create React App bundle. The public site is [https://balinca.onrender.com/](https://balinca.onrender.com/).

## Build

The host must provide the same `REACT_APP_FIREBASE_*` variables as `.env.example` **before** `npm run build`. Create React App bakes them into the JavaScript. Changing them later requires a new build.

```bash
npm ci
npm run build
```

Serve the `build/` directory. The site has no server process of its own.

## Client-side routes

A refresh on `/quiz` or `/simulation` must return `index.html`. This repo includes:

- `public/_redirects` — `/* /index.html 200`, used by Netlify and some other static hosts
- `public/.htaccess` — Apache rewrite, plus caching and security headers

On Render, configure the static site (or the rewrite rules for the web service) so unknown paths serve `index.html`. `.htaccess` is not read by Render’s default runtime.

The demo URL is also written into `public/index.html` (canonical and Open Graph) and `public/sitemap.xml`. Update those if the hostname changes.

## Firebase

Rules in the repo are not applied by the static host.

```bash
firebase deploy --only firestore:rules,storage
```

Use the project id that matches `REACT_APP_FIREBASE_PROJECT_ID`. Enable the auth providers you expose in the UI, and authorise the production domain under Authentication → Settings → Authorised domains (include `balinca.onrender.com` for the demo).

## Checks after a deploy

- `/` loads the sign-in screen over HTTPS.
- A hard refresh on `/quiz-landing` still loads the app.
- Registering a user creates `users/{uid}` and does not surface a permission error in the console.
- Google sign-in, if enabled, returns to the same host.
