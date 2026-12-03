# SauceDemo – Playwright Test Automation

Automated end-to-end testing project for the [SauceDemo](https://www.saucedemo.com/) web application using **Playwright** and **TypeScript**.

The project follows the **Page Object Model (POM)** design pattern to improve test organization, maintainability, and reusability.

## Tech Stack

- Playwright
- TypeScript
- Node.js
- Page Object Model (POM)
- GitHub Actions (CI)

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

The project includes 17 automated test cases covering:

- Homepage loading and title validation
- Successful login
- Inventory page validation
- Product listing and product details
- Product sorting
- Adding and removing products from the shopping cart
- Sidebar menu interactions
- Navigation to the shopping cart

## Page Object Model

The project uses separate page classes to encapsulate page locators and actions:

- `LoginPage`: login form elements and login action.
- `InventoryPage`: inventory elements, product actions, sorting, and sidebar locators.

This approach separates test logic from page implementation and makes the tests easier to maintain.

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

Install Playwright browsers:

```bash
npx playwright install
```

## Running Tests

Run all tests:

```bash
npm test
```

Run tests with the browser visible:

```bash
npm run test:headed
```

Open the HTML report:

```bash
npm run report
```

## Continuous Integration

This project uses **GitHub Actions** to automatically execute the Playwright test suite on pushes and pull requests to the `main` and `master` branches.

The workflow installs dependencies, sets up Playwright browsers, runs the tests, and uploads the HTML report as a workflow artifact.

## Author

QA Engineer | Manual Testing | Test Automation with Playwright and TypeScript

[GitHub Profile](https://github.com/Elenagarros)