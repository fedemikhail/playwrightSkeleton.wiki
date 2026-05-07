Yes, correct. In Playwright, your “test class” is usually a spec file:

tests/content/content-validation.spec.ts


How DB connection is set up

You create DB connection in a fixture:

// fixtures/test.fixture.ts

import { test as base } from '@playwright/test';
import { DbClient } from '../db/dbClient';
import { ContentQueries } from '../db/queries/content.queries';

type Fixtures = {
  db: DbClient;
  contentQueries: ContentQueries;
};

export const test = base.extend<Fixtures>({
  db: async ({}, use) => {
    const db = new DbClient();

    await use(db);

    await db.close();
  },

  contentQueries: async ({ db }, use) => {
    await use(new ContentQueries(db));
  }
});

export { expect } from '@playwright/test';

This means:

db: async ({}, use) => {
    const db = new DbClient();
    await use(db);
    await db.close();
}

Playwright will:

create DB connection before the test
pass it into the test
close DB connection after the test
DB client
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
Query class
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
Page object
// pages/ContentEditorPage.ts

import { Page } from '@playwright/test';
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
}
Component
// components/RightPanel.ts

import { expect, Page } from '@playwright/test';

export class RightPanel {
  private readonly root;

  constructor(private readonly page: Page) {
    this.root = page.locator('#awe-buttonList');
  }

  async clickValidate(): Promise<void> {
    await this.root.getByRole('button', { name: 'Validate' }).click();
  }

  async clickButton(name: string): Promise<void> {
    await this.root.getByRole('button', { name }).click();
  }

  async waitUntilLoaded(): Promise<void> {
    await expect(this.root).toBeVisible();
  }
}
Add page to fixture
// fixtures/test.fixture.ts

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
Test file
// tests/content/content-validation.spec.ts

import { test, expect } from '../../fixtures/test.fixture';
import { env } from '../../config/env';

test('validate content editor messages', async ({
  contentEditorPage,
  contentQueries
}) => {
  const rows = await contentQueries.getTvEpisodes(env.airline);

  expect(rows.length).toBeGreaterThan(0);

  await contentEditorPage.open();

  await contentEditorPage.clickValidate();

  await expect(contentEditorPage.page.locator('.publish-validation')).toContainText([
    'Synopsis is required.',
    'Runtime shall be greater than 00:00:00.'
  ]);
});

One correction: if page is private inside ContentEditorPage, do not access it directly in test. Better expose a page method:

async expectValidationMessages(expected: string[]): Promise<void> {
  const messages = this.page.locator('#awe-formContent .publish-validation');

  for (const message of expected) {
    await expect(messages).toContainText(message);
  }
}

Then test becomes cleaner:

test('validate content editor messages', async ({
  contentEditorPage,
  contentQueries
}) => {
  const rows = await contentQueries.getTvEpisodes(env.airline);

  expect(rows.length).toBeGreaterThan(0);

  await contentEditorPage.open();
  await contentEditorPage.clickValidate();

  await contentEditorPage.expectValidationMessages([
    'Synopsis is required.',
    'Runtime shall be greater than 00:00:00.'
  ]);
});

Main idea:

spec file → uses fixture
fixture → creates page object and DB query object
page object → uses component
component → handles reusable UI
db query object → handles SQL

So the test stays clean and readable.
