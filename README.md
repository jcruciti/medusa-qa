# 🔱 Medusa QA

Automated testing framework using Playwright tailored for Medusa-based applications, fully integrated with an enterprise-grade Agile project management structure.

---

## 🚀 Technical Stack
* **Core Automation Engine:** Playwright
* **Runtime Environment:** Node.js
* **Database Validation:** PostgreSQL
* **Infrastructure & Isolation:** Docker
* **CI/CD Pipeline:** GitHub Actions
* **Project Management & Governance:** Jira Software (Scrum Framework)

---

## 🏗️ Project Architecture & Directory Structure

This repository follows a structured, production-ready layout for automated end-to-end testing, framework maintenance, and test isolation:

medusa-qa/
├── .github/               # GitHub Actions CI/CD workflows and automation pipelines
├── docs/                  # Project testing documentation, plans, and strategies
├── node_modules/          # Project technical dependencies (Node.js ecosystem)
├── sql/                   # Database scripts and seeds used for test state isolation
├── test-results/          # Local test execution artifacts (videos, screenshots, trace viewers)
├── tests/                 # Core testing codebase (Page Objects, E2E specs, API tests)
├── .env.example           # Template for required environment variables
├── .gitignore             # Git ignored files and secure system credentials
├── docker-compose.yml     # Containerized architecture setups for local database or app isolation
├── package.json           # Project manifest, script aliases, and dependency definitions
├── package-lock.json      # Locked versions of npm dependencies
├── playwright.config.js   # Global Playwright execution engine configuration
└── README.md              # Main project presentation blueprint (This document)

### 📁 Core Directory Breakdown
* **`.github/`**: Houses automated Continuous Integration (CI) workflows. Every Pull Request triggers a regression check.
* **`tests/`**: The neural center of the automation suite, structured utilizing the **Page Object Model (POM)** pattern for high maintainability.
* **`sql/`**: Contains relational database seeds to ensure each testing iteration executes against a pristine data baseline, avoiding data pollution.
* **`playwright.config.js`**: Tailored to orchestrate multi-browser parallel execution (Chromium, Firefox, WebKit), responsive testing configurations, and integrated reporting endpoints.

---

## 🗺️ End-to-End QA Automation Lifecycle (Sprint Execution)

The software validation lifecycle inside our Sprints is structured into 6 defined stages:

* **Stage 1: Requirement Analysis & Refinement (Shift-Left):** The QA engineer participates in refinement sessions, assessing acceptance criteria, predicting edge cases, and ensuring user stories meet the Definition of Ready (DoR) before coding begins.
* **Stage 2: Test Strategy & Automation Mapping:** Risk analysis decides which paths warrant automated regression vs. human inspection based on business impact and frequency.
* **Stage 3: Test Scenario Design & Documentation:** Test logic is mapped out in structured scenarios within the `docs/` folder or test management platform prior to any scripting phase.
* **Stage 4: Test Automation Scripting & Local Execution:** Scripts are built using the Page Object Model (POM) pattern in the `tests/` directory, backed by stable test data layers via SQL and isolated environments.
* **Stage 5: Code Review & Continuous Integration (CI/CD Quality Gate):** Automated scripts are submitted via Pull Requests. Every PR triggers a workflow in `.github/` that executes headless test suites across multiple browsers. Passing is mandatory for deployment.
* **Stage 6: Defect Management & Reporting:** Test outputs (`test-results/`) are evaluated. Faults are immediately recorded in Jira via structured defect templates, tracking metrics to review during Sprint Retrospectives.

---

## 🧠 Automation Strategy & ROI Criteria

To maintain a highly efficient pipeline and avoid automation maintenance fatigue, this project uses a strict ROI/Risk criteria matrix to separate Manual Exploratory scope from Automated E2E scope:

### 🚀 Automated Scope (The Playwright Suite)
* **Regression Testing:** High-frequency workflows triggered on every Pull Request via CI/CD pipelines.
* **Core Business Paths (Happy Paths):** Critical user journeys where failure results in immediate revenue loss (e.g., User Authentication, Cart Operations, and Checkout pipelines).
* **Data-Driven Scenarios:** Validation routines requiring repetitive data entry or backend state generation (handled via PostgreSQL seeds).

### 👤 Manual Scope (Human-Centric Testing)
* **Exploratory & Ad-hoc Testing:** Used during early feature development to uncover edge cases and design flaws before script codification.
* **Usability & UX Assessment:** Visual alignments, look-and-feel evaluations, and human component interaction.
* **Low-Risk/Low-Frequency Paths:** Corner cases with low business impacts that yield negative return on investment (ROI) if automated.

---

## 📊 Agile Governance & Jira Setup (Project Name: `Medusa QA` | Key: `MEDUSA`)

This technical framework is backed by a custom, high-efficiency Jira Scrum lifecycle tracking system. The setup has been optimized to maintain a lean structure while ensuring zero bug leakage.

### 📋 Issue Types Mapping

| Issue Type | Scope | Ownership | Estimation Metric |
| :--- | :--- | :--- | :--- |
| **Story** | New features delivering user value. | Product Owner / Dev | Story Points (Fibonacci) |
| **Task** | QA infrastructure, framework setup, and test planning. | QA Engineer | Story Points / Hours |
| **Bug** | Functional flaws, regressions, or integration errors. | QA (Reporter) / Dev (Assignee) | Priority Based (Low to Blocker) |
| **Epic** | High-level testing initiatives or major system modules. | QA Lead / Product Owner | Unestimated (Container only) |

### 🔄 Workflow Transitions & Quality Gates
The delivery process enforces a strict 6-stage lifecycle to guarantee code stability before hitting production. All statuses are globally transitionable (`Any Status ➔ Status`) to maintain maximum agility and prevent artificial board blockages.

[To Do] ➔ [In Progress] ➔ [In Review] ➔ [Ready for QA] ➔ [In Testing] ➔ [Done]

* **`To Do`**: Backlog items refined and prioritized for the active Sprint.
* **`In Progress`**: Development or test automation scripts currently being written.
* **`In Review`**: Code review (PR) phase for bug fixes or test automation scripts.
* **`Ready for QA`**: The official DevOps gate. Triggered when the code is deployed to the Staging environment.
* **`In Testing`**: Active execution window for manual exploratory testing and automated regression scripts.
* **The Defect Loop**: If a Bug or Story fails validation during `In Testing`, it is immediately routed back to `In Progress` with attached logs and screenshots, ensuring clear ownership tracking without manual overhead.

### 🏷️ System Categorization (Context Fields Layout)
To optimize the cognitive load of developers and QA engineers during fast-paced Sprints, the issue sidebar (**Context Fields**) was customized and prioritized into three logical zones:

1. **Execution Zone (Top):** Status, Assignee, Sprint, and Story point estimate for immediate daily alignment.
2. **Technical Scope Zone (Middle):** Priority, Component (Custom single-choice dropdown), and Parent to understand business impact and architecture.
3. **Timeline Zone (Bottom):** Due date, Labels, Start date, and Team for long-term tracking and metadata.

#### Custom Component Dropdown Options:
* Frontend — UI-related visual bugs or frontend validation tasks.
* Backend / API — Integration, endpoint failures, or database issues.
* Automation (Cypress/Playwright) — Automation script maintenance, framework chores, and library upgrades.
* Manual Testing — Exploratory test suites, documentation chores, and manual plans.
* Performance / Load — Stress testing scripts and infrastructure threshold analysis.
  * Help Text Description: Select the technical layer or testing scope related to this item.

### ⚙️ Automated Quality Gates (Jira Automation Rules)
* **Rule 1 - Automated QA Assignment:** When an issue transitions to `In Testing`, it automatically assigns the issue to the `User who triggered the event` (the QA engineer currently validating it).
* **Rule 2 - Definition of Done (DoD) Gate:** When all sub-tasks under a Story are moved to `Done`, the parent Story automatically transitions to `Ready for QA`, alerting the engineering team of test availability.

---

## 🛠️ Configured Professional Bug Template

Every bug reported in this project must follow the mandatory standard template pre-configured as the **Default Value** of the **Description** field in Jira. This eliminates back-and-forth communication between QA and developers.

h2. 📋 Bug Description
{color:#de350b}*Quick summary of the issue:*{color}
Insert a brief overview of the bug here.

---

h2. 🎯 Steps to Reproduce
# Navigate to the URL or section (e.g., /login)
# Fill in the email field with an invalid format (e.g., user@)
# Click the "Sign In" button

---

h2. 🧪 Expected vs. Actual Results
* Expected Result: The system should display a validation message: "Invalid email format."
* Actual Result: The system crashes and displays a blank screen (500 Error).

---

h2. ⚙️ Technical Details & Logs
* Test Data / Credentials: e.g., User qa_test@medusa.com
* Log Snippets:
{code:javascript
// Paste console or API error logs here
{code}

---

h2. 📱 Test Environment
* Browser / OS: Chrome / Windows 11
* Device / Resolution: Desktop (1920x1080)

---

## 💻 Run Tests Locally

Follow these commands to spin up the local environment and run the automated test suites:

### 1. Setup Dependencies
```bash
npm install

### 2. Run E2E Automation Suite
```bash
npx playwright test

### 3. View Test Execution Reports
```bash
npx playwright show-report