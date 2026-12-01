# TaskFlow Autotests

[![UI tests](https://github.com/A160LKN/taskflow-autotests/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/A160LKN/taskflow-autotests/actions/workflows/tests.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-3d5f8a)](LICENSE)

[RU](README.md)

UI tests for my [TaskFlow](https://github.com/A160LKN/TaskFlow) app — a task tracker in HTML, CSS and JavaScript.

**Application under test:** https://a160lkn.github.io/TaskFlow/

**Allure report of the latest run:** https://a160lkn.github.io/taskflow-autotests/

## About

- **Purpose:** UI tests for TaskFlow with Selenium and pytest.
- **Problem it solves:** Show stable Page Object UI tests that do not depend on run order, with an Allure report.
- **Who it is for:** Engineers starting out in test automation.
- **Status:** Complete; runs in CI and publishes an Allure report.

## Stack

- Python 3.10+
- Selenium WebDriver 4
- pytest
- Allure Report

## What is tested — 21 tests

**Tasks**
- adding a task and its position in the list;
- task priority;
- validation (parameterised test): empty title, spaces only, too short;
- XSS protection: HTML in a title is shown as text;
- marking done, progress bar and counter;
- editing by double click;
- deletion and undo;
- tasks persist after a page reload.

**Filters and search**
- "All / Active / Completed" filters (parameterised test);
- case-insensitive search and the "Nothing found" message;
- clearing completed tasks.

**Settings**
- RU/EN language switch and counter translation;
- theme switch;
- theme and language persist after a reload.

## Highlights

- **Page Object** pattern;
- locators by **`data-testid`** attributes that I built into the app specifically for automated tests;
- **explicit waits** instead of `time.sleep`;
- every test runs in a clean browser — tests are independent;
- **Allure report** with steps and a screenshot on failure;
- headless runs for servers and CI;
- **CI on GitHub Actions**: tests run on every change and daily on a schedule; the Allure report is published to GitHub Pages.

## Structure

```
├── pages
│   ├── base_page.py       — shared methods and the data-testid locator
│   └── taskflow_page.py   — the app's Page Object
├── tests
│   ├── test_tasks.py      — tasks
│   ├── test_filters.py    — filters and search
│   └── test_settings.py   — language and theme
├── conftest.py            — browser and app fixtures, screenshot on failure
├── pytest.ini
└── requirements.txt
```

## Running

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# tests against the published app
pytest

# tests against a local copy (e.g. VS Code Live Server)
TASKFLOW_URL=http://127.0.0.1:5500/index.html pytest

# headless
HEADLESS=1 pytest

# Allure report
allure serve allure-results
```

## Authorship and license

© 2026 Aibol Kazbayev. The source code is available under the MIT License ([LICENSE](LICENSE)): you may use, modify and distribute it provided the copyright notice is kept. The project name and visual identity are not licensed.

Questions and suggestions — [aibolkazbayev@gmail.com](mailto:aibolkazbayev@gmail.com) · [LinkedIn](https://www.linkedin.com/in/aibolkazbayev/). Vulnerabilities — see the [security policy](https://github.com/A160LKN/.github/blob/main/SECURITY.md).
