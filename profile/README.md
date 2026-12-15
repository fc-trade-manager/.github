<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/hero-dark.png">
  <img alt="FC Trade Manager: track cards, trades, profit and price alerts" src="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/hero-light.png" width="100%">
</picture>

<h1 align="center">FC Trade Manager</h1>

<p align="center">
  <b>A trading portfolio tracker for football Ultimate Team cards, built end to end with a full QA stack.</b><br>
  API · web app · test environment · unit, API, E2E and performance tests · CI pipeline
</p>

<p align="center">
  <a href="https://github.com/fc-trade-manager/environment/actions/workflows/qa.yml"><img alt="QA pipeline" src="https://github.com/fc-trade-manager/environment/actions/workflows/qa.yml/badge.svg"></a>
  <a href="https://github.com/fc-trade-manager/backend/actions/workflows/ci.yml"><img alt="Backend CI" src="https://github.com/fc-trade-manager/backend/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://github.com/fc-trade-manager/frontend/actions/workflows/ci.yml"><img alt="Frontend CI" src="https://github.com/fc-trade-manager/frontend/actions/workflows/ci.yml/badge.svg"></a>
</p>

> **Unofficial fan project.** It is not affiliated with, endorsed by or connected to Electronic Arts. The card catalog is illustrative and every price is fictional.

> **The mobile version is still in an early stage.** The phone in the hero image is there for looks: the web app was built and tested mainly on desktop. Apart from the 360 px E2E checks, the mobile layout has had little testing.

> **No live demo yet.** The application is not online for now. I'm working on deploying it, and this README will get the link as soon as it's available. In the meantime, you can run the whole stack on your machine by following [Try it locally](#try-it-locally).

---

## What it does

You keep a **watchlist** of cards with buy and sell targets, register your **trades**, and the app tells you how much you really made: profit is calculated **after the market's 5% fee**, using the average buy price. A background service creates an **alert** when a card's price reaches one of your targets.

| | |
| --- | --- |
| 📈 **Market** | Search the catalog with filters and pagination, see price history for 24 h, 7 d and 30 d |
| 👀 **Watchlist** | Targets, last price, 24 h change and the distance to each target |
| 💰 **Trades & dashboard** | Buys and sells with profit after fees, total profit, best and worst sale, open positions |
| 🔔 **Alerts** | One alert each time a price crosses a target, re-armed when the price comes back |

<p align="center">
  <img alt="Dashboard and watchlist of the FC Trade Manager web app" src="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/product-shot.png" width="90%">
</p>

## Why this project exists

It is a **portfolio project** that shows two things: building a small system with care for its business rules, and proving that it works with automated tests that run in a pipeline. Some of the decisions behind it:

- **Profit follows the game's economy.** A sale pays 5% to the market, and profit uses the average cost of the buys made up to that moment. Simple, predictable and documented.
- **A position can never go negative, at any point in time.** Trades can be edited or deleted, so every change is simulated over the card's whole timeline and validated before anything is saved.
- **There is no external price source.** Prices are immutable snapshots (`manual` or `simulated`), and a background service keeps the simulated history going.
- **Alerts fire once per crossing.** They re-arm when the target changes or the price crosses back, so the user is not flooded.
- **The suites found real bugs.** The E2E tests at 360 px exposed two responsiveness problems in the front end; they are documented, linked to issues and handled explicitly in the tests instead of being hidden.

## Architecture

```mermaid
flowchart LR
    U([Browser]) --> W["Web app<br/>React + Vite"]
    W -->|REST + JWT| A["API<br/>ASP.NET Core"]
    A --> D[("PostgreSQL")]
    S["Price simulation<br/>background service"] --> D
    L["Alert check<br/>background service"] --> D
    A --- S
    A --- L
```

| Layer | Technology |
| --- | --- |
| API | .NET 10, ASP.NET Core, EF Core, JWT with rotating refresh tokens |
| Database | PostgreSQL 17 |
| Web app | React 19, TypeScript, Vite |
| Environment | Docker Compose (test mode and demo mode) |

## Repositories

| Area | Repository | What it is |
| --- | --- | --- |
| **Application** | [backend](https://github.com/fc-trade-manager/backend) | REST API: business rules, persistence, background services and xUnit unit tests |
| | [frontend](https://github.com/fc-trade-manager/frontend) | React client with unit tests and `data-testid` selectors for the E2E suite |
| **Environment** | [environment](https://github.com/fc-trade-manager/environment) | Docker Compose files and the **QA pipeline** |
| | [price-seed-script](https://github.com/fc-trade-manager/price-seed-script) | Python script that generates a fictional price history |
| **Quality** | [api-testing](https://github.com/fc-trade-manager/api-testing) | Postman collection run with Newman: auth, catalog, prices, watchlist, trades, alerts, data isolation |
| | [e2e-testing](https://github.com/fc-trade-manager/e2e-testing) | Playwright: the five critical user flows, including a 360 px mobile project |
| | [performance-testing](https://github.com/fc-trade-manager/performance-testing) | k6: smoke, load, mixed workload, stress and the alert cycle |
| **Documentation** | [docs](https://github.com/fc-trade-manager/docs) | Requirements, test plan, decisions and diagrams |

## Quality strategy

Each layer has one job, and the same test plan drives all of them.

<p align="center">
  <img alt="Test layers: unit, API, end-to-end and performance" src="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/test-pyramid.jpeg" width="70%">
</p>

| Layer | Tool | Focus |
| --- | --- | --- |
| Unit | xUnit (back end), unit tests (front end) | Business rules, services, validation |
| API | Postman + Newman | Contract, status codes, rules through HTTP, isolation between users |
| End to end | Playwright | Critical flows through the real UI, session and token refresh, empty states, 360 px layout |
| Performance | k6 | Latency per route, mixed workload, stress and spike, alert delay |

Some things done on purpose:

- **Tests set up data through the API**, not the UI, and only the login test uses the login screen.
- **Prices are global, so parallel E2E tests get their own cards** (by spec and by worker). Two tests writing to the same card used to overwrite each other.
- **Performance limits are per route** (a `name` tag on every request), and heavy cases (a user with 500 trades, a card with 10,000 price snapshots) have their own probes.
- **Waiting for a background job without sleeping.** Alert tests poll the API instead of using fixed delays.

## The pipeline

The `qa` workflow in [environment](https://github.com/fc-trade-manager/environment) builds the stack from the repositories and runs the three suites in parallel, each one against its own throwaway environment.

```mermaid
flowchart LR
    T([Run workflow]) --> API["api<br/>Newman"]
    T --> E2E["e2e<br/>Playwright"]
    T --> PERF["perf<br/>k6"]
    API --> S["Summary<br/>+ reports"]
    E2E --> S
    PERF --> S
```

Every job checks out the repositories side by side, starts Docker Compose in test mode, generates a fresh price history and runs its suite. Reports (Newman, Playwright traces and k6 dashboards) are kept as artifacts. The logic lives in shell scripts, so the YAML stays thin and portable to other CI systems.

<p align="center">
  <img alt="A green run of the QA pipeline" src="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/pipeline-run.png" width="90%">
</p>

<p align="center">
  <img alt="Newman, Playwright and k6 reports" src="https://raw.githubusercontent.com/fc-trade-manager/.github/main/profile/images/reports.png" width="100%">
</p>

## Try it locally

Clone `backend`, `frontend` and `environment` **side by side**, then:

```bash
cd environment
docker compose --profile ui up -d --build --wait
```

Open <http://localhost:5173>. The API is at <http://localhost:5041>. For price charts, load the fictional price history with the [price-seed-script](https://github.com/fc-trade-manager/price-seed-script); the [environment README](https://github.com/fc-trade-manager/environment#readme) has the exact steps and the test-mode commands.

## Documentation

Requirements, the test plan, architecture decisions and diagrams are in [docs](https://github.com/fc-trade-manager/docs). Each repository has its own README with setup, structure and known limitations, in English and Portuguese.

---

<p align="center">
  Built by <b>João Pedro</b>
  <!-- TODO: add links, e.g. · <a href="https://www.linkedin.com/in/your-profile">LinkedIn</a> · <a href="https://your-portfolio.example">Portfolio</a> -->
  <br>
  <sub>Each repository has its own license. Not affiliated with Electronic Arts.</sub>
</p>
