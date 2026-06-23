# selenium-web-testing-suite

![Tests](https://github.com/RyanLorenzen/selenium-web-testing-suite/actions/workflows/tests.yml/badge.svg)

A functional UI test automation framework built with Python, Selenium WebDriver, and pytest — following the **Page Object Model (POM)** design pattern.

Built to demonstrate real-world test automation practices: clean separation of test logic from page interactions, explicit waits, reusable fixtures, and structured reporting.

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10+ | Core language |
| Selenium 4 | Browser automation |
| pytest | Test runner and assertions |
| pytest-html | HTML test reports |
| Page Object Model | Design pattern for maintainability |

---

## Project Structure

```
selenium-web-testing-suite/
│
├── pages/                      # Page Object classes
│   ├── base_page.py            # Shared Selenium helper methods
│   ├── login_page.py           # Login page interactions
│   ├── dynamic_page.py         # Dynamic loading page
│   └── checkboxes_page.py      # Checkboxes page
│
├── tests/                      # Test suites
│   ├── test_login.py           # 8 login scenarios (valid, invalid, edge cases)
│   ├── test_dynamic_loading.py # Async content / explicit wait tests
│   └── test_checkboxes.py      # Element state and interaction tests
│
├── conftest.py                 # Pytest fixtures (WebDriver setup/teardown)
├── requirements.txt            # Dependencies
└── README.md
```

---

## Test Coverage

### Login (`tests/test_login.py`)
- Valid login → redirects to secure page
- Valid login → success flash message displayed
- Valid login → logout button visible
- Invalid username → error message displayed
- Invalid password → error message displayed
- Empty credentials → error message displayed
- Failed login → user remains on login page

### Dynamic Loading (`tests/test_dynamic_loading.py`)
- Page loads successfully
- Start button is present
- Dynamic content appears after clicking Start
- Loading spinner disappears after content loads

### Checkboxes (`tests/test_checkboxes.py`)
- Two checkboxes present on page
- Default states are correct
- Toggle checked → unchecked and vice versa
- Double toggle restores original state

---

## Setup & Running Tests

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/selenium-web-testing-suite.git
cd selenium-web-testing-suite
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** You'll need Google Chrome installed. ChromeDriver is managed automatically via `webdriver-manager`.

### 3. Run all tests

```bash
pytest tests/
```

### 4. Run in headless mode (no browser window)

```bash
pytest tests/ --headless
```

### 5. Generate an HTML report

```bash
pytest tests/ --html=report.html --self-contained-html
```

---

## Design Principles

- **Page Object Model** — each page has its own class. Tests never contain raw locators, keeping them readable and maintainable.
- **Explicit waits** — all element interactions use `WebDriverWait` rather than `time.sleep()`, making tests faster and more reliable.
- **Fixture-based setup** — `conftest.py` handles WebDriver lifecycle cleanly across all tests.
- **Single Responsibility** — `BasePage` handles Selenium mechanics; page classes handle page-specific logic; test files handle assertions only.

---

## Target Application

All tests run against [The Internet](https://the-internet.herokuapp.com/) — a publicly available test practice site maintained by Dave Haeffner. No account required, no rate limits.

---

## CI/CD

This project uses GitHub Actions to automatically run the full test suite on every push to `main`. The badge at the top of this README reflects the current status of the latest run.

---

## Author

**Ryan Lorenzen** — QA Analyst & Test Automation Engineer  
ISTQB CTAL-TAE | Selenium | Python | Cape Town, South Africa  
[LinkedIn](https://www.linkedin.com/in/ryan-lorenzen-69b120a3) · [GitHub](https://github.com/RyanLorenzen)
