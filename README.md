# Enterprise Playwright Automation Framework

An enterprise-ready Playwright + TypeScript automation framework demonstrating how UI and API test automation scales beyond a single team: Page Object Model design, CI execution via GitHub Actions, and a folder structure built for distributed QA teams.

## What it demonstrates

- **Page Object Model** — page interactions encapsulated in `pages/`, keeping tests readable and resilient to UI change
- **UI and API coverage** — browser tests and API tests in one framework, one reporting pipeline
- **CI-first execution** — GitHub Actions workflow in `.github/`, headless by default
- **Failure evidence** — screenshots on failure and video retained on failure, HTML report for every run
- **Enterprise structure** — `config/`, `pages/`, and `tests/` separated so teams can own areas independently

## Project structure

| Path | Purpose |
|---|---|
| `pages/` | Page objects |
| `tests/` | UI and API test specs |
| `config/` | Environment and framework configuration |
| `playwright.config.ts` | Test directory, timeouts, retries, base URL, reporters, failure artifacts |
| `.github/` | CI workflow |

## Setup

```bash
npm install
npx playwright install
```

## Run tests

```bash
npm test            # headless run
npm run test:headed # headed run for debugging
npm run report      # open the HTML report
```

Configuration defaults (see `playwright.config.ts`): 30s test timeout, 1 retry, headless, screenshot only on failure, video retained on failure. Point `baseURL` at your environment to run against a real application.

## Design principles

1. **Automate for signal, not count** — a smaller suite teams trust beats a large suite they ignore.
2. **Page objects own the UI** — selectors and interactions live in one place; tests express intent.
3. **CI is the source of truth** — if it does not run in the pipeline, it does not protect the release.
4. **Evidence on failure** — every failure should arrive with screenshot, video, and report, not a mystery.

## Author

**Tarun Kumar** — Lead Software Engineer / Quality Engineering Leader, 17+ years in enterprise software quality engineering, test automation architecture, and CI/CD quality governance. IEEE Senior Member.

- LinkedIn: [linkedin.com/in/tarunqai](https://www.linkedin.com/in/tarunqai)
- ORCID: [0009-0000-5560-7924](https://orcid.org/0009-0000-5560-7924)
- Companion framework: [Enterprise QA Strategy Blueprint](https://github.com/tarun061184/enterprise-qa-strategy-blueprint)

## License

MIT — see [LICENSE](LICENSE).
