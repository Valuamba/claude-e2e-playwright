# e2e-playwright

Claude Code plugin for E2E testing with Playwright. Provides architecture guidance for domain-based test structure, page objects, API clients, factories, fixtures, auth setup, and test data isolation.

## Installation

```bash
# Add marketplace (one-time)
/plugin marketplace add Valuamba/claude-e2e-playwright

# Install plugin
/plugin install e2e-playwright@valuamba-claude-e2e-playwright
```

Or for local development/testing:

```bash
claude --plugin-dir /path/to/claude-e2e-playwright
```

## Skills

### e2e-playwright

E2E testing architecture guideline. Enforces a separate top-level `e2e/` package with domain-based structure, page objects exposing user actions, API clients for data setup/verification, factories with unique names, custom Playwright fixtures, auth setup with storageState, and test data isolation.

Activates automatically when writing E2E tests, creating page objects, or configuring Playwright.

```
/e2e-playwright:e2e-playwright
```

## Key Patterns

- **Separate package**: `e2e/` at the project root, not inside `ui/src`
- **Domain structure**: `src/domains/<domain>/` with co-located `.page.ts`, `.api.ts`, `.factory.ts`
- **Custom fixtures**: extend Playwright's `test` in `src/app/test.ts`
- **Test style**: Arrange via API/factory, Act via UI, Assert via UI + API
- **Locators**: `getByRole` > `getByLabel` > `getByText` > `getByTestId` > CSS

## License

MIT
