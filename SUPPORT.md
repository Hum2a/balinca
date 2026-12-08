# Support

Balinca is maintained by Humza Butt ([@Hum2a](https://github.com/Hum2a)).

## Questions and bugs

- Search [existing issues](https://github.com/Hum2a/balinca/issues) first.
- Open a [bug report](https://github.com/Hum2a/balinca/issues/new?template=bug_report.yml) if something in the quiz, sign-in, or simulation is broken.
- Open a [feature request](https://github.com/Hum2a/balinca/issues/new?template=feature_request.yml) for new classroom flows or content.

Include the route you were on (`/quiz`, `/simulation`, and so on), the browser, and whether you are using the [hosted demo](https://balinca.onrender.com/) or a local `npm start`. Leave out passwords, Firebase private keys, and `.env` contents.

## Setup help

Local requirements, environment variables, and scripts are in the [README](README.md) and [docs/development.md](docs/development.md). The app will not boot until every `REACT_APP_FIREBASE_*` variable in `.env.example` is set to a Firebase web app you control.

## Security

Suspected vulnerabilities go through [SECURITY.md](SECURITY.md), not a public issue.

## Hosted demo

[https://balinca.onrender.com/](https://balinca.onrender.com/) is the public deployment. The free Render web service can take a short time to wake after it has been idle. That delay is the host, not a bug in the quiz.
