# Playwright Practice Session

[![Playwright](https://img.shields.io/badge/Playwright-1.64.1-45ba4b?logo=playwright&logoColor=white)](https://playwright.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-commonjs-339933?logo=node.js&logoColor=white)](https://nodejs.org/)

A hands-on Playwright and TypeScript/JavaScript test-automation workspace covering browser UI testing, API testing, end-to-end flows, page objects, fixtures, visual snapshots, Cucumber features, and Azure Playwright Service configuration.

## Why this project is useful

- Provides reusable examples for common Playwright scenarios, including locators, waits, assertions, frames, dialogs, tabs, parallel execution, screenshots, and network requests.
- Demonstrates separate JavaScript and TypeScript implementations of page objects and test utilities.
- Includes REST API, API-assisted UI, and end-to-end checkout examples against public practice applications.
- Shows fixtures and custom test bases for sharing test data and setup across suites.
- Includes HTML, list, Allure, and Azure Playwright reporter configurations.
- Keeps experiments organized by subject under [`tests/`](tests/) and supports both Playwright Test and Cucumber-style feature files under [`features/`](features/).

## Prerequisites

- Node.js 18 or later
- npm
- A supported Playwright browser runtime
- Azure CLI and Azure credentials only when using [`playwright.service.config.js`](playwright.service.config.js)

## Getting started

### 1. Clone and install

```powershell
git clone https://github.com/jebudaitya-coder/playwright_practice_session.git
cd playwright_practice_session
npm install
npx playwright install
```

On Windows, install the browsers for each engine you plan to run:

```powershell
npx playwright install chromium
npx playwright install firefox
npx playwright install webkit
```

### 2. Run the default suite

The default [`playwright.config.js`](playwright.config.js) discovers tests in `tests/`, uses Chromium in headless mode, captures screenshots and traces on failure, and produces list and HTML reports.

```powershell
npm test
```

Run a specific file:

```powershell
npx playwright test tests/practiceTests/typesOfLocators.spec.js
```

Run tests tagged with `@Web` or `@Api`:

```powershell
npm run webTests
npm run apiTests
```

Run the complete suite in headed Chromium:

```powershell
npx playwright test --config=playwright.config_CC1.js
```

### 3. View reports

```powershell
npx playwright show-report
```

The HTML report is written to `playwright-report/`. Execution output is stored in `test-results/`, while Allure output is stored in `allure-results/` and can be viewed using an Allure viewer.

## Usage examples

### Page-object test

```javascript
const { test } = require('@playwright/test');
const { LoginPage } = require('../../pages/LoginPage');

test('login successfully', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goToLoginPage();
  await loginPage.validLogin('your-email@example.com', 'your-password');
});
```

Example source: [`tests/pomTests/login.spec.js`](tests/pomTests/login.spec.js)

### API-assisted browser test

```javascript
const { test, request, expect } = require('@playwright/test');

const apiContext = await request.newContext();
const response = await apiContext.post('https://example.com/api/login', {
  data: { email: 'your-email@example.com', password: 'your-password' }
});

expect(response.ok()).toBeTruthy();
```

API examples are grouped under [`tests/apiTests/`](tests/apiTests/). Keep credentials and tokens outside source-controlled test files by moving them to environment variables or Playwright secrets for new work.

### Add a new test

Place Playwright tests under `tests/` and use a descriptive file name ending in `.spec.js` or `.spec.ts`:

```javascript
const { test, expect } = require('@playwright/test');

test('loads the home page', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example Domain/);
});
```

## Project layout

| Path | Purpose |
| --- | --- |
| [`tests/`](tests/) | Playwright JavaScript and TypeScript test suites |
| [`pages/`](pages/) | JavaScript page-object classes |
| [`pages-ts/`](pages-ts/) | TypeScript page-object classes |
| [`features/`](features/) | Cucumber feature files and support steps |
| [`excel-test-scenarios/`](excel-test-scenarios/) | Spreadsheet-based test scenarios |
| [`jenkins/`](jenkins/) | Jenkins-related automation assets |
| [`playwright.config.js`](playwright.config.js) | Default Chromium and reporting configuration |
| [`playwright.config_CC1.js`](playwright.config_CC1.js) | Chrome and WebKit projects with retries and workers |
| [`playwright.service.config.js`](playwright.service.config.js) | Azure Playwright Service configuration |

## Configurations

- `playwright.config.js`: default configuration for Chromium, list/HTML reporting, screenshots, and traces.
- `playwright.config_CC1.js`: Chrome and WebKit projects, parallel workers, retries, screenshots, geolocation, and HTTPS flexibility.
- `playwright.service.config.js`: combines the base configuration with Azure Playwright Service and Azure credentials.

## Getting help

- Read the official [Playwright documentation](https://playwright.dev/docs/intro).
- Review the [Playwright API reference](https://playwright.dev/docs/api/class-playwright).
- Search or open an issue in [GitHub Issues](https://github.com/jebudaitya-coder/playwright_practice_session/issues).
- Include the test command, configuration file, Node/npm versions, browser version, and relevant `test-results/` or report details when reporting a problem.

## Maintainers and contributing

Maintained by [jebudaitya-coder](https://github.com/jebudaitya-coder).

Contributions are welcome:

1. Create or choose a GitHub issue.
2. Create a focused branch for the change.
3. Add or update tests and keep existing suites passing.
4. Open a pull request with a clear summary and test results.

Please avoid committing real credentials, personal data, generated reports, browser artifacts, or local editor settings.
