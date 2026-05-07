# Playwright Framework – DB + POM + Component Usage Guide

## ✅ Test File

Yes — your test file is:

tests/content/content-validation.spec.ts

In Playwright, this replaces the idea of a "test class" (like in Java/TestNG).

---

# 🧱 Architecture Overview
Test → Fixture → Page → Component
↓
DB (Queries)


---

# 🔌 DB Connection Setup

## 1. DB Client

```ts
// db/dbClient.ts

import { Pool } from 'pg';
import { env } from '../config/env';

export class DbClient {
  private pool = new Pool({
    host: env.dbHost,
    port: env.dbPort,
    database: env.dbName,
    user: env.dbUser,
    password: env.dbPassword
  });

  async query<T>(sql: string, params: unknown[] = []): Promise<T[]> {
    const result = await this.pool.query(sql, params);
    return result.rows as T[];
  }

  async close(): Promise<void> {
    await this.pool.end();
  }
}
2. Query Layer
// db/queries/content.queries.ts

import { DbClient } from '../dbClient';

export class ContentQueries {
  constructor(private readonly db: DbClient) {}

  async getTvEpisodes(airline: string) {
    return this.db.query(
      `
      SELECT episode_title, platforms
      FROM tv_episode_test_data
      WHERE airline = $1
      `,
      [airline]
    );
  }
}
🧪 Fixture Setup (Injection Layer)
// fixtures/test.fixture.ts

import { test as base } from '@playwright/test';
import { DbClient } from '../db/dbClient';
import { ContentQueries } from '../db/queries/content.queries';
import { ContentEditorPage } from '../pages/ContentEditorPage';

type Fixtures = {
  db: DbClient;
  contentQueries: ContentQueries;
  contentEditorPage: ContentEditorPage;
};

export const test = base.extend<Fixtures>({
  db: async ({}, use) => {
    const db = new DbClient();
    await use(db);
    await db.close();
  },

  contentQueries: async ({ db }, use) => {
    await use(new ContentQueries(db));
  },

  contentEditorPage: async ({ page }, use) => {
    await use(new ContentEditorPage(page));
  }
});

export { expect } from '@playwright/test';
📄 Page Object
// pages/ContentEditorPage.ts

import { Page, expect } from '@playwright/test';
import { RightPanel } from '../components/RightPanel';

export class ContentEditorPage {
  constructor(private readonly page: Page) {}

  rightPanel(): RightPanel {
    return new RightPanel(this.page);
  }

  async open(): Promise<void> {
    await this.page.goto('/content/editor');
  }

  async clickValidate(): Promise<void> {
    await this.rightPanel().clickValidate();
  }

  async expectValidationMessages(expected: string[]): Promise<void> {
    const messages = this.page.locator('#awe-formContent .publish-validation');

    for (const msg of expected) {
      await expect(messages).toContainText(msg);
    }
  }
}
🧩 Component (Reusable UI)
// components/RightPanel.ts

import { Page, expect } from '@playwright/test';

export class RightPanel {
  private readonly root;

  constructor(private readonly page: Page) {
    this.root = page.locator('#awe-buttonList');
  }

  async waitUntilLoaded(): Promise<void> {
    await expect(this.root).toBeVisible();
  }

  async clickButton(name: string): Promise<void> {
    await this.root.getByRole('button', { name }).click();
  }

  async clickValidate(): Promise<void> {
    await this.clickButton('Validate');
  }

  async clickTranslation(): Promise<void> {
    await this.clickButton('Translation');
  }
}
🧪 Test Example
// tests/content/content-validation.spec.ts

import { test, expect } from '../../fixtures/test.fixture';
import { env } from '../../config/env';

test('validate content editor messages', async ({
  contentEditorPage,
  contentQueries
}) => {
  // Get test data from DB
  const rows = await contentQueries.getTvEpisodes(env.airline);

  expect(rows.length).toBeGreaterThan(0);

  // UI actions
  await contentEditorPage.open();
  await contentEditorPage.clickValidate();

  // Assertions
  await contentEditorPage.expectValidationMessages([
    'Synopsis is required.',
    'Runtime shall be greater than 00:00:00.'
  ]);
});
🔁 Execution Flow
What happens when test runs:
Playwright starts test
Fixture creates:
DB connection
Query object
Page object
Test executes:
Gets data from DB
Uses page object
Page uses component
Assertions run
DB connection is closed automatically
✅ Key Principles
Tests
❌ No locators
❌ No SQL
✅ Only business flow
Pages
Encapsulate page logic
Use components
Provide clean methods
Components
Reusable UI sections
Scoped (root-based)
No test logic
DB Layer
Isolated in db/queries
No SQL in tests
🧠 Summary
Test
 ├── uses Fixture
 │     ├── DB Client
 │     ├── Queries
 │     └── Page Object
 │            └── Component
🚀 Result
Clean tests
Reusable components
Scalable framework
Easy DB integration
CI/CD ready