# Installation Guide

## Project Goal

This repository focuses on QA Automation engineering practices using:

- Playwright
- JavaScript
- API Testing
- PostgreSQL validation
- CI/CD
- Docker
- Modern web application testing

The goal is to practice automated testing in a real-world environment without maintaining a full application codebase inside this repository.

---

## Repository Structure

```txt
qa-medusa-lab/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── tests/
│   ├── e2e/
│   ├── api/
│   ├── db/
│   ├── fixtures/
│   ├── pages/
│   ├── helpers/
│   └── data/
│
├── sql/
│
├── docs/
│   ├── installation.md
│   ├── test-strategy.md
│   └── architecture.md
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── package.json
├── playwright.config.js
└── README.md
```

---

## Prerequisites

Install the following tools before starting:

- Node.js LTS (>= 20)
- Docker Desktop
- Git
- VS Code

---

## macOS Setup (Recommended)

Install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Verify installation:

```bash
brew --version
```

Install useful tools:

```bash
brew install tree jq
brew install --cask docker
```

---

## Clone Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd qa-medusa-lab
```

---

## Install Dependencies

```bash
npm install
```

---

## Important Note

This repository does NOT include the application.

The application must be installed separately in a different directory.

---

## Create Medusa App (External)

```bash
npx create-medusa-app@latest backend
```

---

## Environment Variables

Create a `.env` file based on `.env.example`:

```env
BASE_URL=http://localhost:8000
API_URL=http://localhost:9000

DB_HOST=localhost
DB_PORT=5432
DB_USER=Postgres
DB_PASSWORD=postgres
DB_NAME=medusa
```

---

## Install Playwright Browsers

```bash
npx playwright install
```

---

## Run Tests

```bash
npx playwright test
```

---

## Open HTML Report

```bash
npx playwright show-report
```

---

## Open Trace Viewer

```bash
npx playwright show-trace trace.zip
```

---

## Suggested Test Coverage

### UI Tests

- Login
- Registration
- Add to cart
- Checkout flow
- Navigation
- Responsive behavior

### API Tests

- Authentication
- Product API
- Order API

### DB Tests

- Order validation
- Data integrity
- User consistency

---

## CI/CD

GitHub Actions:

```
.github/workflows/playwright.yml
```

Pipeline should:

- install dependencies
- run tests
- upload reports
- store artifacts

---

## Future Improvements

- Page Object Model (POM)
- Fixtures
- API abstraction layer
- Visual testing
- Parallel execution
- Test data factories
```
