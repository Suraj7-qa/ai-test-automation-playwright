# 📚 Documentation Index

Welcome to the AI-Powered Playwright Test Automation Framework documentation.

---

## 🚀 Quick Navigation

| Document | Purpose | Audience |
|----------|---------|----------|
| [🏃 Local Execution](./runbooks/local-execution.md) | Run tests locally (headed, debug, tags) | Developers, QA |
| [🔄 CI/CD Execution](./runbooks/ci-execution.md) | GitHub Actions, GitLab CI, Azure DevOps | DevOps, QA Leads |
| [🐛 Debug Failures](./runbooks/debug-failures.md) | Troubleshooting flaky tests, locators, common issues | QA Engineers |
| [📋 Test Plan](./Test-Plan-E2E.docx) | E2E strategy, scope, schedule, risks, reporting | QA Leads, Managers |
| [🔗 Traceability Matrix](./traceability-matrix.xlsx) | Requirements ↔ Test Cases mapping | QA, Business Analysts |
| [🐛 Bug Reports](./bug-reports/bugs.xlsx) | Bug tracking with severity/priority/status | QA, Developers |

---

## 🎯 Framework at a Glance

```
┌─────────────────────────────────────────────────────────────┐
│                    TEST EXECUTION FLOW                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────┐    ┌──────────────┐    ┌──────────────────┐  │
│  │  Tests   │───▶│  Page Steps  │───▶│  Page Elements   │  │
│  │ (*.spec) │    │ (*.steps.ts) │    │ (*.json)         │  │
│  └──────────┘    └──────────────┘    └──────────────────┘  │
│       │                │                     │              │
│       ▼                ▼                     ▼              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              TEST DATA (data.json)                    │  │
│  └──────────────────────────────────────────────────────┘  │
│       │                                                    │
│       ▼                                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           PLAYWRIGHT CORE + BROWSERS                  │  │
│  │  Chromium • Firefox • WebKit • Mobile Chrome • iOS   │  │
│  └──────────────────────────────────────────────────────┘  │
│       │                                                    │
│       ▼                                                    │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              REPORTERS                                │  │
│  │  HTML • JSON • JUnit • Allure-ready • Screenshots    │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Test Coverage Summary (599 Test Cases)

| Module | Test Cases (Workbook) | Test Case ID Range |
|--------|----------------------|-------------------|
| **Authentication** | 49 | DWS-TC-0001–0049 |
| **Home** | 24 | DWS-HOME-001–024 |
| **Navigation** | 47 | DWS-NAV-001–047 |
| **Search** | 40 | DWS-SRCH-001–040 |
| **Books** | 40 | DWS-BOOKS-001–040 |
| **Computers** | 48 | DWS-COMP-001–048 |
| **Electronics** | 70 | ELEC-001–070 |
| **Apparel & Shoes** | 30 | DWS-APPAREL-001–030 |
| **Digital Downloads** | 40 | DD-001–040 |
| **Jewelry** | 60 | DWS-JEW-001–060 |
| **Gift Cards** | 40 | DWS-GC-001–040 |
| **Wishlist** | 22 | DWS-WISH-001–022 |
| **Checkout** | 64 | DWS-CHK-001–064 |
| **My Account** | 25 | DWS-MYACC-001–025 |
| **TOTAL** | **14 modules** | **599 test cases** |

---

## 🏷️ Test Organization

### Test Tags
| Tag | Description | Use Case | Approx. Tests |
|-----|-------------|----------|---------------|
| `@smoke` | Critical path, fast feedback | Pre-merge, daily | ~35 |
| `@regression` | Full feature coverage | Release, scheduled | 169 |
| `@negative` | Error handling, invalid inputs | Regression runs | ~25 |
| `@critical` | Business-critical flows | Hotfix validation | ~8 |

### Test Naming Convention
```typescript
// Format: MODULE-ID: Description @tags
test('DWS-TC-0006: Valid user login with correct credentials @smoke @regression @critical', async () => {
  // ...
});

test('DWS-BOOKS-009: Add Computing and Internet book to cart @smoke @regression @critical', async () => {
  // ...
});

test('DWS-COMP-017: Add configured desktop to cart @smoke @regression @critical', async () => {
  // ...
});

test('DWS-NAV-001: Navigate to Books category from header @smoke @regression', async () => {
  // ...
});
```

---

## 🔧 Configuration Files

| File | Purpose |
|------|---------|
| `playwright.config.ts` | Main Playwright configuration (5-browser matrix) |
| `config/config.json` | Framework-specific settings |
| `.env` | Environment variables (not committed) |
| `.env.example` | Template for environment config |
| `tsconfig.json` | TypeScript compilation settings |
| `package.json` | Dependencies & scripts |

---

## 📊 Reports & Artifacts

| Report | Location | Description |
|--------|----------|-------------|
| HTML Report | `playwright-report/index.html` | Interactive test results |
| JSON Results | `test-results/results.json` | Machine-readable results |
| JUnit XML | `test-results/results.xml` | CI/CD integration |
| Screenshots | `test-results/**/*.png` | Failure screenshots |
| Videos | `test-results/**/*.webm` | Failure recordings |
| Traces | `test-results/**/*.zip` | Debug traces (first retry) |

---

## 🤖 AI-Assisted Development

This framework was built with **GitHub Copilot** assistance:

- **Test Generation** - Copilot generated test specs from requirements
- **Page Objects** - Copilot created page steps from JSON locators
- **Locators** - Copilot suggested resilient selectors (data-testid → ARIA → CSS)
- **Documentation** - Copilot drafted README, runbooks, inline comments
- **CI/CD** - Copilot created GitHub Actions workflow with matrix strategy
- **Refactoring** - Copilot Chat for code improvements and bug fixes

---

## 📞 Support

| Channel | Purpose |
|---------|---------|
| GitHub Issues | Bug reports, feature requests |
| GitHub Discussions | Questions, ideas, showcase |
| Pull Requests | Contributions, fixes |

---

## 🔗 External Resources

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [GitHub Actions Docs](https://docs.github.com/en/actions)
- [Page Object Model Pattern](https://playwright.dev/docs/pom)