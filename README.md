# Custom Keyboard Collective [![Coverage Status](https://coveralls.io/repos/github/acostajs/custom-keyboard-collective/badge.svg)](https://coveralls.io/github/acostajs/custom-keyboard-collective)

A full stack **Django** app for people who love custom mechanical keyboards.

Today it's a community-driven shop: members browse keyboards and gear, buy with **Stripe**, and share reviews that others can vote on, comment on and flag for moderation. The project is now growing into a **social network for keyboard enthusiasts**, where builds, reviews and conversations are the center of the app.

Every feature ships with tests: unit, integration, API, end-to-end with Playwright, smoke and Locust load tests, all running in CI across several Python versions.

🌐 Project page: [acostajs.github.io/pages/custom-keyboard-collective.html](https://acostajs.github.io/pages/custom-keyboard-collective.html)

---

# Features

* Member accounts with registration and login
* Product catalog organized by category
* Reviews with voting, comments and moderation flags
* Shopping cart and Stripe payments
* French translations

---

# Roadmap: from store to social network

* **Profiles and build showcases:** members post their keyboard builds with photos, parts and sound tests
* **Feed and follows:** follow other members and see their builds, reviews and comments
* **API + React frontend:** expose the app through **Django REST Framework** and build the social features in **React**
* Keep the store as a marketplace section inside the community

---

# Tech Stack

### Application

* Django
* Python

### Testing

* pytest
* Playwright
* Requests
* Locust

### Code Quality

* Ruff
* GitHub Actions
* Lefthook

### Development

* Astral uv

---

# Project Structure

```text
tests/
    api/
    docs/
    e2e/
    integration/
    performance/
    smoke/
    unit/

account/
cart/
inventory/
review/
shop/
```

The **tests/** folder contains different types of automated tests:

* **Unit tests** for business logic, models, and helper functions
* **Integration tests** for application workflows
* **API tests** for endpoints, authentication, and request validation
* **End-to-end browser tests** using Playwright
* **Smoke tests** to quickly verify the application starts correctly
* **Performance tests** using Locust

---

# Getting Started

## Requirements

* Python
* Astral uv

Install the project dependencies:

```bash
uv sync
```

Apply the database migrations:

```bash
uv run manage.py migrate
```

Start the development server:

```bash
uv run manage.py runserver
```

---

# Running Tests

Run the complete test suite:

```bash
uv run pytest
```

Run the Ruff linter:

```bash
uv run ruff check .
```

Run only a specific test suite:

```bash
uv run pytest tests/unit/
uv run pytest tests/api/
uv run pytest tests/e2e/
uv run pytest tests/smoke/
```

Run the performance tests:

```bash
uv run task perf
```

Generate a performance report:

```bash
uv run task perf-report
```

---

# Continuous Integration

The project includes automated quality checks that run on every commit and pull request.

These checks include:

* Automated test execution
* Static code analysis with Ruff
* Multi-version Python compatibility testing
* Regression testing

---

# License

This project is licensed under the MIT License.
