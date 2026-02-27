# Cypress E2E Tests — Picture Website

<div align="center">

![Cypress E2E](https://img.shields.io/badge/Cypress-E2E%20Tests-17202C?style=for-the-badge&logo=cypress&logoColor=white)

**End-to-end test automation suite for a gallery website, built with Cypress.**

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](LICENSE)
[![CI](https://github.com/leolunardelli/picture-website-cypress-testingE2E/actions/workflows/ci.yml/badge.svg)](https://github.com/leolunardelli/picture-website-cypress-testingE2E/actions/workflows/ci.yml)

[![Cypress](https://img.shields.io/badge/Cypress-13-17202C?style=flat-square&logo=cypress)](https://www.cypress.io/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Mocha](https://img.shields.io/badge/Mocha-Test%20Runner-8D6748?style=flat-square&logo=mocha&logoColor=white)](https://mochajs.org/)

</div>

---

## Objective

Ensure quality and functionality of a picture gallery website through automated E2E tests that simulate real user behavior — navigation, uploads, form validation, and responsiveness.

---

## Demo

<!-- Add a GIF showing test execution -->
<!-- ![Cypress Tests Running](cypress-demo.gif) -->

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| **Cypress** | E2E test framework |
| **JavaScript ES6+** | Test scripts |
| **Mocha** | Test runner (built into Cypress) |
| **GitHub Actions** | CI pipeline for automated test runs |

---

## Tests Implemented

- ✅ Navigation between pages
- ✅ Image upload flow
- ✅ Form validation (required fields, formats)
- ✅ Mobile/desktop responsiveness
- ✅ Page load performance

---

## Getting Started

### Prerequisites

- Node.js >= 16
- npm or yarn

### Installation & Running

```bash
# Clone the repository
git clone https://github.com/leolunardelli/picture-website-cypress-testingE2E.git
cd picture-website-cypress-testingE2E

# Install dependencies
npm install

# Open Cypress Test Runner (interactive)
npx cypress open

# Or run tests headless
npx cypress run
```

---

## Project Structure

```
picture-website-cypress-testingE2E/
├── cypress/
│   ├── e2e/                    # Test specs
│   ├── fixtures/               # Test data (JSON)
│   ├── support/                # Custom commands & setup
│   └── screenshots/            # Auto-captured on failure
├── cypress.config.js           # Cypress configuration
├── package.json                # Dependencies & scripts
├── .github/
│   └── workflows/ci.yml        # CI pipeline
├── LICENSE                     # MIT License
└── README.md                   # Documentation
```

---

## CI Pipeline

Tests run automatically on every push and PR via GitHub Actions:

```
┌──────────────┐     ┌────────────────┐     ┌──────────────────┐
│  npm install │────▶│  cypress run   │────▶│  Upload artifacts│
└──────────────┘     └────────────────┘     └──────────────────┘
```

Screenshots and videos are uploaded as CI artifacts for debugging.

---

## Test Coverage

| Area | Scenarios | Status |
|------|-----------|--------|
| Navigation | Page transitions, links | ✅ |
| Upload | Image upload flow | ✅ |
| Forms | Validation, error states | ✅ |
| Responsive | Mobile & desktop viewports | ✅ |
| Performance | Load times | ✅ |

---

## Key Learnings

- Cypress E2E test automation best practices
- Robust CSS selectors for stable tests
- CI integration with artifact capture
- Test-driven quality assurance

---

## Roadmap

- [ ] Add visual regression testing
- [ ] Increase scenario coverage
- [ ] Add API intercept tests
- [ ] Integrate with Cypress Dashboard

---

## Author

**Leonardo Lunardelli** — QA & Frontend Developer

- [GitHub](https://github.com/leolunardelli)
- [LinkedIn](https://linkedin.com/in/leolunardelli)

## License

[MIT](LICENSE)
