# SauceDemo – Playwright Test Automation

[![Playwright Tests](https://github.com/Elenagarros/saucedemo-playwright-automation/actions/workflows/playwright.yml/badge.svg)](https://github.com/Elenagarros/saucedemo-playwright-automation/actions/workflows/playwright.yml)

End-to-end test automation project for the [SauceDemo](https://www.saucedemo.com/) web application using **Playwright** and **TypeScript**.

The project applies the **Page Object Model (POM)** design pattern to organize test code, improve maintainability, and separate test logic from page interactions.

## Tech Stack

- **Playwright** – End-to-end test automation
- **TypeScript** – Programming language
- **Node.js** – Runtime environment
- **Page Object Model (POM)** – Test architecture
- **GitHub Actions** – Continuous Integration (CI)

## Project Structure

```text
saucedemo-playwright-automation/
├── .github/
│   └── workflows/
│       └── playwright.yml
├── pages/
│   ├── InventoryPage.ts
│   └── LoginPage.ts
├── tests/
│   └── saucedemo.spec.ts
├── .gitignore
├── package.json
├── package-lock.json
├── playwright.config.ts
└── tsconfig.json
```

## Test Coverage

The project includes **17 automated test cases** covering:

- Homepage loading and title validation
- Successful login
- Inventory page validation
- Product listing and product details
- Product sorting
- Adding and removing products from the shopping cart
- Sidebar menu interactions
- Navigation to the shopping cart

### Test Execution Report

All 17 automated tests passed successfully.

![Playwright Test Report](playwright-report.png)

## Page Object Model

The project uses dedicated page classes to encapsulate locators and page interactions:

- `LoginPage`: login form elements and login action.
- `InventoryPage`: inventory elements, product interactions, sorting, and sidebar navigation.

This structure helps keep test scenarios readable and makes page-specific changes easier to maintain.

## Installation

Clone the repository:

```bash
git clone https://github.com/Elenagarros/saucedemo-playwright-automation.git
cd saucedemo-playwright-automation
```

Install dependencies:

```bash
npm ci
```

Install the Chromium browser:

```bash
npx playwright install chromium
```

## Running Tests

Run the complete test suite:

```bash
npm test
```

Run tests with the browser visible:

```bash
npm run test:headed
```

Open the HTML test report:

```bash
npm run report
```

## Continuous Integration

GitHub Actions automatically runs the Playwright test suite on pushes and pull requests to the `main` and `master` branches.

The workflow:

1. Checks out the repository.
2. Sets up Node.js.
3. Installs project dependencies.
4. Installs Playwright browsers.
5. Executes the automated tests.
6. Uploads the HTML report as a workflow artifact.

## Author

**QA Engineer | Manual Testing | Test Automation with Playwright and TypeScript**

[GitHub Profile](https://github.com/Elenagarros)
