# Contributing to Balinca

Thanks for helping improve Balinca, the financial-literacy quiz and investment simulation.

## Ways to contribute

- Report a bug or request a feature with the GitHub issue templates.
- Fix a defect, clarify copy in the quiz, or improve accessibility of an existing screen.
- Improve documentation under `docs/` and this file.

## Before you start

1. Search [open issues](https://github.com/Hum2a/balinca/issues) so you do not duplicate work.
2. For anything larger than a small fix, open an issue first and describe the change.
3. Read [docs/development.md](docs/development.md) for local setup.

## Development setup

```bash
git clone https://github.com/Hum2a/balinca.git
cd balinca
npm install
cp .env.example .env
# Fill REACT_APP_FIREBASE_* with a Firebase project you control
npm start
```

Use Node.js 18 or later. Do not commit `.env` or any real API keys.

## Pull requests

1. Fork the repository and create a branch from `master`.
2. Keep the change focused. Documentation-only and code changes can be separate PRs when they are unrelated.
3. Match the style of the surrounding file (functional React components, CSS next to the component that uses it).
4. Run `npm test -- --watchAll=false` when you touch behaviour covered by tests. Run `npm run build` if you change routing, public files, or environment handling.
5. Fill in the pull request template: what changed, how you tested it, and any screenshots for UI work.
6. Do not add secrets, production Firebase config, or generated `build/` output.

`* @Hum2a` is the code owner in `.github/CODEOWNERS`.

## Security

Please do not file public issues for vulnerabilities. Follow [SECURITY.md](SECURITY.md).

## Code of conduct

Participation is covered by the [Contributor Covenant](CODE_OF_CONDUCT.md).
