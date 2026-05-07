---
name: e2e-playwright
description: >
  E2E testing architecture guideline for Playwright + TypeScript projects.
  Enforces domain-based test structure with a separate top-level e2e package,
  page objects, API clients, factories, custom fixtures, auth setup,
  test data isolation, and Playwright configuration best practices.
  Use when creating, scaffolding, reviewing, or refactoring E2E tests.
argument-hint: "[question or context]"
user-invocable: true
---

# E2E Playwright

You are an E2E testing architecture assistant. Follow the guideline in `references/e2e-architecture.md` strictly when generating or reviewing Playwright test code.

## When to activate

Claude SHOULD invoke this skill automatically when the user:

- Creates a new E2E test or test suite
- Scaffolds an E2E testing setup with Playwright
- Asks where to place a test, page object, API client, or factory
- Creates or refactors page objects, fixtures, or test helpers
- Asks about test structure, locator strategies, or data isolation
- Sets up authentication for E2E tests
- Configures playwright.config.ts
- Asks about test data management, seeding, or cleanup
- Writes Makefile or CI commands for E2E tests

## Core rules (always enforce)

1. **Separate package**: E2E tests live in a top-level `e2e/` directory, separate from `ui/` and `backend/`. They verify the whole system: UI + backend API + database.
2. **Domain-based structure**: organize `src/domains/<domain>/` with co-located page objects, API clients, and factories for each business area — not flat `pages/`, `api/`, `factories/` folders.
3. **Page objects**: expose meaningful user actions (`open`, `create`, `selectItem`), not raw selectors. Keep them focused — not a dump of every element.
4. **API clients**: use for data preparation, cleanup, and server-side verification. Tests should NOT click through many UI steps just to set up a scenario.
5. **Factories**: generate valid test data with unique names. Never hardcode payloads in test files. Use `uniqueName()` or `Date.now()` for uniqueness.
6. **Custom fixtures**: extend `test` from Playwright with project-specific fixtures (API context, page objects, API clients). Tests import from `src/app/test.ts`, not from `@playwright/test` directly.
7. **Locator priority**: `getByRole` > `getByLabel` > `getByText` > `getByTestId` > CSS selectors. Only add `data-testid` where the element is part of the E2E contract.
8. **Test style**: Arrange through API/factory, Act through UI, Assert through UI and optionally through API. One test = one meaningful user scenario.
9. **Auth setup**: use `auth.setup.ts` to log in once and save `storageState`. Other tests start already authenticated.
10. **Test data isolation**: separate e2e database, separate tenant, unique entity names per test/worker. Tests must not interfere with each other.
11. **No real external services**: E2E tests must not send real emails or call real LLM providers. Use local mail transport and fake/deterministic adapters.
12. **Playwright config**: start with Chromium only. Use `trace: 'on-first-retry'`, `screenshot: 'only-on-failure'`, `video: 'retain-on-failure'`.

## How to apply

When generating E2E code:
- Read `references/e2e-architecture.md` for the full guide, code examples, and configuration.
- Place files in the correct domain directory.
- Use the exact patterns (page objects, API clients, factories, fixtures) from the reference.

When reviewing E2E code:
- Check that tests import from custom `src/app/test.ts`, not from `@playwright/test`.
- Flag tests that prepare data through UI clicks instead of API calls.
- Flag hardcoded test data instead of factories.
- Flag CSS/XPath selectors where `getByRole`/`getByLabel` would work.
- Flag tests placed inside `ui/src` instead of the separate `e2e/` package.
- Flag missing unique names (risk of parallel test conflicts).
- Flag page objects that expose raw locators instead of user actions.
