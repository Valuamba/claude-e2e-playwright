# E2E Testing Architecture

## Core Idea

Playwright tests should live in a separate top-level `e2e` package that verifies the application as a whole: UI + local backend API + test data.

There is no need to build a huge custom testing framework, but it is worth separating scenarios, page objects, API clients, fixtures, and test data factories from the beginning.

---

## 1. Where to Place the Tests

Do NOT put E2E tests inside `ui/src`, because they are not only related to the React application. They also depend on the backend, database, tenant setup, seeding, email/LLM mocks, and docker-compose.

```
.
├── backend
├── ui
├── infra
├── docs
├── e2e
│   ├── package.json
│   ├── package-lock.json
│   ├── playwright.config.ts
│   ├── .env.example
│   ├── README.md
│   ├── tests
│   │   ├── setup
│   │   │   ├── seed.setup.ts
│   │   │   └── auth.setup.ts
│   │   ├── smoke
│   │   │   └── app-opens.spec.ts
│   │   ├── campaigns
│   │   │   ├── create-campaign.spec.ts
│   │   │   └── run-campaign.spec.ts
│   │   ├── campaign-runs
│   │   │   └── campaign-run-status.spec.ts
│   │   ├── cases
│   │   │   └── cases-list.spec.ts
│   │   ├── suppliers
│   │   │   └── create-supplier.spec.ts
│   │   ├── products-batches
│   │   │   └── upload-products-batch.spec.ts
│   │   └── email
│   │       └── email-flow.spec.ts
│   ├── src
│   │   ├── app
│   │   │   ├── config.ts
│   │   │   ├── routes.ts
│   │   │   └── test.ts
│   │   ├── domains
│   │   │   ├── campaigns
│   │   │   │   ├── campaigns.api.ts
│   │   │   │   ├── campaigns.factory.ts
│   │   │   │   ├── campaigns.page.ts
│   │   │   │   └── campaign-runs.page.ts
│   │   │   ├── cases
│   │   │   │   ├── cases.api.ts
│   │   │   │   ├── cases.factory.ts
│   │   │   │   └── cases.page.ts
│   │   │   ├── suppliers
│   │   │   │   ├── suppliers.api.ts
│   │   │   │   ├── suppliers.factory.ts
│   │   │   │   └── suppliers.page.ts
│   │   │   ├── products-batches
│   │   │   │   ├── products-batches.api.ts
│   │   │   │   ├── products-batches.factory.ts
│   │   │   │   └── products-batches.page.ts
│   │   │   └── email
│   │   │       ├── email.api.ts
│   │   │       ├── email.factory.ts
│   │   │       └── email.page.ts
│   │   └── shared
│   │       ├── api
│   │       │   ├── http.ts
│   │       │   └── response.ts
│   │       ├── fixtures
│   │       │   ├── api.fixture.ts
│   │       │   ├── pages.fixture.ts
│   │       │   └── tenant.fixture.ts
│   │       ├── pages
│   │       │   ├── app-shell.page.ts
│   │       │   └── components
│   │       │       ├── data-table.component.ts
│   │       │       ├── modal.component.ts
│   │       │       └── toast.component.ts
│   │       ├── test-data
│   │       │   └── constants.ts
│   │       └── utils
│   │           ├── unique.ts
│   │           └── wait.ts
│   ├── playwright
│   │   └── .auth
│   │       └── .gitkeep
│   └── test-results
├── docker-compose.yml
├── docker-compose.e2e.yml
└── Makefile
```

The `e2e` directory is a separate package. It can use Node.js and TypeScript even though the backend is written in Python. This is fine because Playwright tests interact with the system externally: through the browser and through HTTP API calls.

---

## 2. Domain-Based Structure

Split the test code by **business domains**, not only by technical folders like `pages`, `api`, and `factories`.

For each domain, keep everything related to that area together:

```
campaigns
├── campaigns.api.ts       # API client for preparing and checking data
├── campaigns.factory.ts   # test data generator
├── campaigns.page.ts      # page object for the campaigns UI
└── campaign-runs.page.ts  # page object for run/status UI
```

The actual test scenarios stay in `tests`:

```
e2e/tests/campaigns/create-campaign.spec.ts
e2e/tests/campaigns/run-campaign.spec.ts
```

This keeps test scenarios readable while preventing technical details from leaking into every spec file.

---

## 3. Layers

```
tests/*.spec.ts
   ↓ use
fixtures
   ↓ compose
page objects + api clients + test data factories
   ↓ interact with
UI through browser + backend API through HTTP
```

---

## 4. Tests

Tests should describe user-facing scenarios. A test should read almost like a business flow:

```ts
test('creates a campaign and shows it in the list @smoke', async ({
  campaignsPage,
  campaignsApi,
}, testInfo) => {
  const campaign = makeCampaign({
    name: `E2E Campaign ${testInfo.workerIndex}-${Date.now()}`,
  });

  await campaignsPage.open();
  await campaignsPage.create(campaign);

  await expect(campaignsPage.rowByName(campaign.name)).toBeVisible();

  await expect.poll(async () => {
    return campaignsApi.findByName(campaign.name);
  }).not.toBeNull();
});
```

The test shows **what is being verified**, but it does not expose CSS selectors, backend URLs, DTO details, or table implementation details.

Test style:

```
Arrange: prepare unique data (via factory or API)
Act: perform the action through UI
Assert UI: verify what the user sees
Assert API: optionally verify backend state
```

---

## 5. Page Objects

Page objects contain UI actions and locators. They expose meaningful user actions, not raw selectors.

```ts
// e2e/src/domains/campaigns/campaigns.page.ts

import { expect, type Locator, type Page } from '@playwright/test';

type CampaignInput = {
  name: string;
  description?: string;
};

export class CampaignsPage {
  constructor(private readonly page: Page) {}

  async open() {
    await this.page.goto('/campaigns');
    await expect(
      this.page.getByRole('heading', { name: /campaigns/i }),
    ).toBeVisible();
  }

  async create(input: CampaignInput) {
    await this.page
      .getByRole('button', { name: /create campaign|new campaign/i })
      .click();

    await this.page.getByLabel(/name/i).fill(input.name);

    if (input.description) {
      await this.page.getByLabel(/description/i).fill(input.description);
    }

    await this.page.getByRole('button', { name: /save|create/i }).click();
    await expect(this.page.getByText(/created|success/i)).toBeVisible();
  }

  rowByName(name: string): Locator {
    return this.page.getByRole('row', { name: new RegExp(name, 'i') });
  }
}
```

A page object should NOT become a huge dump of every element on the page. Expose meaningful user actions:

```
open
create
selectSupplier
runCampaign
openCase
uploadBatch
```

---

## 6. API Clients

API clients are used to:

- Prepare data quickly
- Clean up data
- Verify server-side state after UI actions
- Avoid clicking through many UI steps just to set up a scenario

```ts
// e2e/src/domains/campaigns/campaigns.api.ts

import type { APIRequestContext } from '@playwright/test';
import { expectOkJson } from '../../shared/api/response';

type CreateCampaignDto = {
  name: string;
  description?: string;
};

export class CampaignsApi {
  constructor(private readonly request: APIRequestContext) {}

  async create(payload: CreateCampaignDto) {
    const response = await this.request.post('/api/campaigns', {
      data: payload,
    });

    return expectOkJson(response);
  }

  async findByName(name: string) {
    const response = await this.request.get('/api/campaigns', {
      params: { search: name },
    });

    const data = await expectOkJson(response);
    return (
      data.items?.find((item: { name: string }) => item.name === name) ?? null
    );
  }

  async deleteById(id: string) {
    const response = await this.request.delete(`/api/campaigns/${id}`);
    return response.ok();
  }
}
```

---

## 7. Factories

Factories generate valid test data. Better than hardcoding payloads inside test files.

```ts
// e2e/src/domains/campaigns/campaigns.factory.ts

import { uniqueName } from '../../shared/utils/unique';

export function makeCampaign(
  overrides: Partial<{
    name: string;
    description: string;
  }> = {},
) {
  return {
    name: uniqueName('campaign'),
    description: 'Created by Playwright E2E test',
    ...overrides,
  };
}
```

Unique name helper:

```ts
// e2e/src/shared/utils/unique.ts

export function uniqueName(prefix: string): string {
  return `${prefix}-${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
}
```

---

## 8. Fixtures

Fixtures assemble test dependencies: API context, API clients, page objects, tenant context, and authentication.

```ts
// e2e/src/app/test.ts

import {
  test as base,
  expect,
  type APIRequestContext,
} from '@playwright/test';
import { E2E_API_URL, E2E_TENANT_ID } from './config';

import { CampaignsApi } from '../domains/campaigns/campaigns.api';
import { CampaignsPage } from '../domains/campaigns/campaigns.page';
import { SuppliersApi } from '../domains/suppliers/suppliers.api';
import { SuppliersPage } from '../domains/suppliers/suppliers.page';

type Fixtures = {
  api: APIRequestContext;

  campaignsApi: CampaignsApi;
  suppliersApi: SuppliersApi;

  campaignsPage: CampaignsPage;
  suppliersPage: SuppliersPage;
};

export const test = base.extend<Fixtures>({
  api: async ({ playwright }, use) => {
    const api = await playwright.request.newContext({
      baseURL: E2E_API_URL,
      extraHTTPHeaders: {
        'X-Tenant-ID': E2E_TENANT_ID,
      },
    });

    await use(api);
    await api.dispose();
  },

  campaignsApi: async ({ api }, use) => {
    await use(new CampaignsApi(api));
  },

  suppliersApi: async ({ api }, use) => {
    await use(new SuppliersApi(api));
  },

  campaignsPage: async ({ page }, use) => {
    await use(new CampaignsPage(page));
  },

  suppliersPage: async ({ page }, use) => {
    await use(new SuppliersPage(page));
  },
});

export { expect };
```

Tests import the custom test object instead of importing from Playwright directly:

```ts
import { test, expect } from '../../src/app/test';
```

---

## 9. Playwright Configuration

Start with Chromium only. Add Firefox/WebKit later for CI regression runs.

```ts
// e2e/playwright.config.ts

import { defineConfig, devices } from '@playwright/test';
import path from 'node:path';

const UI_URL = process.env.E2E_UI_URL ?? 'http://127.0.0.1:5173';
const API_URL = process.env.E2E_API_URL ?? 'http://127.0.0.1:8000';

export default defineConfig({
  testDir: './tests',

  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,

  reporter: process.env.CI
    ? [['list'], ['html', { open: 'never' }]]
    : [['list'], ['html']],

  use: {
    baseURL: UI_URL,
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },

  webServer: process.env.E2E_SKIP_WEBSERVER
    ? undefined
    : [
        {
          name: 'Backend',
          command: 'make backend-dev',
          cwd: path.join(__dirname, '..'),
          url: `${API_URL}/health`,
          timeout: 120_000,
          reuseExistingServer: !process.env.CI,
        },
        {
          name: 'Frontend',
          command: 'npm run dev -- --host 127.0.0.1 --port 5173',
          cwd: path.join(__dirname, '../ui'),
          url: UI_URL,
          timeout: 120_000,
          reuseExistingServer: !process.env.CI,
        },
      ],

  projects: [
    {
      name: 'setup',
      testMatch: /.*\.setup\.ts/,
    },
    {
      name: 'chromium',
      use: {
        ...devices['Desktop Chrome'],
      },
      dependencies: ['setup'],
    },
  ],
});
```

---

## 10. Authentication

Use a setup project to log in once and save `storageState`:

```ts
// e2e/tests/setup/auth.setup.ts

import { test as setup, expect } from '@playwright/test';
import path from 'node:path';

const authFile = path.join(__dirname, '../../playwright/.auth/user.json');

setup('authenticate', async ({ page }) => {
  await page.goto('/login');

  await page.getByLabel(/email/i).fill(process.env.E2E_USER_EMAIL!);
  await page.getByLabel(/password/i).fill(process.env.E2E_USER_PASSWORD!);
  await page.getByRole('button', { name: /sign in|login/i }).click();

  await expect(page.getByRole('navigation')).toBeVisible();

  await page.context().storageState({ path: authFile });
});
```

If tests mutate server-side user state, one shared account can cause problems during parallel execution. In that case, either create a separate user/tenant per worker or temporarily run E2E with `workers: 1`.

---

## 11. Backend Support for E2E

Avoid adding test-only endpoints to the public API unless really necessary.

Instead, add backend scripts:

```
backend
├── scripts
│   ├── seed_tenant_mvp.py
│   ├── seed_e2e.py
│   └── reset_e2e_db.py
```

Use a separate environment configuration:

```
APP_ENV=e2e
DATABASE_URL=postgresql://.../app_e2e
E2E_TENANT_ID=e2e-tenant
EMAIL_TRANSPORT=local
LLM_PROVIDER=fake
```

E2E tests must NOT accidentally send real emails or call a real LLM provider. Use local mail infrastructure and deterministic fake adapters.

---

## 12. Test Data and Tenancy

E2E tests should use a dedicated e2e tenant:

```
tenant: e2e-tenant
database: app_e2e
users/accounts: test-only users
campaigns/suppliers/cases: created by tests or seed scripts
```

Flow:

```
setup project
  ↓
reset_e2e_db.py or seed_e2e.py
  ↓
create e2e tenant
  ↓
create base reference data
  ↓
run tests
```

Each test should either create its own data through API or rely on stable seed data.

---

## 13. Locators and Test IDs

Basic rule: **test user-visible behavior, not CSS classes or implementation details**.

Preferred locator order:

```
1. getByRole(...)
2. getByLabel(...)
3. getByText(...) for visible non-interactive text
4. getByTestId(...) for complex tables, rows, drag-and-drop, technical elements
5. CSS locator only as a last resort
```

For `data-testid`, use a simple convention:

```
campaigns.create-button
campaigns.table
campaigns.row
campaigns.name-input

suppliers.create-button
suppliers.table
suppliers.row

products-batches.upload-input
products-batches.submit-button
```

Do not add `data-testid` to every `div`. Add it only where the element is part of the E2E testing contract.

---

## 14. What Scenarios to Write First

Start with a small smoke/regression suite, not hundreds of tests.

```
smoke
├── application opens
├── main pages are available
└── API health endpoint is available

suppliers
└── create supplier through UI and verify it through API

products-batches
└── upload batch and see status/list row in UI

campaigns
├── create campaign
├── run campaign
└── see campaign run status

cases
└── cases appear or update after campaign run

email
└── email flow works through local mail backend or fake transport
```

Main principle: **one E2E test should cover one meaningful user scenario**. Do not duplicate every backend unit or integration test in Playwright.

---

## 15. Example Final Test

```ts
// e2e/tests/suppliers/create-supplier.spec.ts

import { test, expect } from '../../src/app/test';
import { makeSupplier } from '../../src/domains/suppliers/suppliers.factory';

test('creates a supplier through UI and shows it in the list @smoke', async ({
  suppliersPage,
  suppliersApi,
}, testInfo) => {
  const supplier = makeSupplier({
    name: `E2E Supplier ${testInfo.workerIndex}-${Date.now()}`,
  });

  await suppliersPage.open();
  await suppliersPage.create(supplier);

  await expect(suppliersPage.rowByName(supplier.name)).toBeVisible();

  await expect.poll(async () => {
    return suppliersApi.findByName(supplier.name);
  }).not.toBeNull();
});
```

---

## 16. Makefile

```makefile
.PHONY: e2e-install e2e e2e-headed e2e-ui e2e-report e2e-seed e2e-reset-db

e2e-install:
	cd e2e && npm ci && npx playwright install --with-deps

e2e:
	cd e2e && npx playwright test

e2e-headed:
	cd e2e && npx playwright test --headed

e2e-ui:
	cd e2e && npx playwright test --ui

e2e-report:
	cd e2e && npx playwright show-report

e2e-seed:
	cd backend && python scripts/seed_e2e.py

e2e-reset-db:
	cd backend && python scripts/reset_e2e_db.py
```

If the environment is launched through Docker Compose, add a separate file:

```
docker-compose.e2e.yml
```

It can contain:

```
backend
postgres-e2e
ui
local smtp / mailserver
fake-llm or LLM_PROVIDER=fake
```

---

## 17. Response Helper

```ts
// e2e/src/shared/api/response.ts

import type { APIResponse } from '@playwright/test';

export async function expectOkJson(response: APIResponse) {
  if (!response.ok()) {
    const body = await response.text();
    throw new Error(
      `API returned ${response.status()}: ${body.slice(0, 500)}`,
    );
  }

  return response.json();
}
```

---

## 18. Config

```ts
// e2e/src/app/config.ts

export const E2E_API_URL =
  process.env.E2E_API_URL ?? 'http://127.0.0.1:8000';
export const E2E_UI_URL =
  process.env.E2E_UI_URL ?? 'http://127.0.0.1:5173';
export const E2E_TENANT_ID = process.env.E2E_TENANT_ID ?? 'e2e-tenant';
```

---

## 19. What Not to Overcomplicate at the Beginning

Do NOT add these things immediately:

- Complex custom test runner
- BDD/Cucumber
- Allure (unless there is a real reporting need)
- A huge BasePage class
- Generic EntityManager abstraction
- Direct SQL queries in every test
- Visual screenshot testing for the whole app

A simple but solid architecture is:

```
separate e2e package
playwright.config.ts
fixtures
domain API clients
domain page objects
factories
controlled seed/reset
stable locators
a small number of smoke/regression scenarios
```

---

## Checklist for a New E2E Test

1. Test lives in `e2e/tests/<domain>/`.
2. Test imports from `src/app/test.ts`, not from `@playwright/test`.
3. Test data created via factory with unique names.
4. Arrange through API/factory, Act through UI, Assert through UI + optionally API.
5. Page object used for UI interactions — no raw selectors in spec files.
6. API client used for data setup/cleanup — no UI clicking for test prep.
7. No hardcoded IDs, names, or timestamps.
8. Test covers one meaningful user scenario, not multiple unrelated checks.
9. Locators use `getByRole`/`getByLabel` before `getByTestId` or CSS.
10. No real external services (email, LLM) — use local/fake adapters.
