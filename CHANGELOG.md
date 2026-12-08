# Changelog

All notable changes to Balinca are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses dates because `package.json` has stayed at `0.1.0` since the first commit. History is summarised from the git log on `master`.

## [Unreleased]

### Added

- Repository guides: contributing, code of conduct, support, changelog, issue and pull request templates, code owners, and editor config.
- `docs/` notes for architecture, local development, and deployment.

### Changed

- README rewritten against the current routes, Firebase environment variables, and scripts.
- Security policy now points reporters at GitHub private vulnerability reporting.

## [2025-04-14]

### Changed

- Quiz question layout, responsive type, and show/hide explanations.
- Investment calculator with a Chart.js growth chart.

## [2025-04-11]

### Changed

- Product name in the document title and web app manifest set to Balinca Quiz.
- SPA fallback added in `public/_redirects` so client routes resolve to `index.html`.

## [2025-04-08]

### Added

- MIT licence.
- `.env.example` for Firebase and optional local settings.
- PWA icons, `sitemap.xml`, and tighter `robots.txt` rules.

### Changed

- Firestore user documents are created on first sign-in and `lastActive` is updated afterwards.
- Content Security Policy allows the inline scripts and styles the build emits, plus Firebase and Google endpoints.
- README author line set to Humza Butt.

## [2025-04-07]

### Changed

- Simulation chart labels and point styles simplified.
- Simulation control layout, typography, and small-screen styles updated.

## [2025-04-06]

### Added

- Create React App project with React Router screens for home, quiz landing, quiz, simulation setup, group creation, simulation, and results.
- Firebase email, Google, and Apple authentication and Firestore helpers.
- Financial quiz questions 0–9, team scoring, and the simulation flow, including spreadsheet controls (`xlsx`).
- Apache `.htaccess` caching and security headers, plus the first production-oriented README.
