### 1. Bypass Authentication through Cookies re-use

```
import { test, expect, BrowserContext } from '@playwright/test';

test.describe('Orange HRM - Bypass Authentication', () => {
  
  test.beforeAll('authenticate', async ({ browser }) => {

    const fs = require('fs');

    if (fs.existsSync('./user.json')) {
      fs.unlinkSync('./user.json');
    }

    const context = await browser.newContext();
    const page = await context.newPage();

    await page.goto('https://opensource-demo.orangehrmlive.com/web/index.php/auth/login');
    await page.getByPlaceholder('Username').click();
    await page.getByPlaceholder('Username').fill('Admin');
    await page.getByPlaceholder('Username').press('Tab');
    await page.getByPlaceholder('Password').fill('admin123');
    await page.getByRole('button', { name: 'Login' }).click();
    await page.getByRole('link', { name: 'Admin' }).click();

    await browser.contexts().forEach(async context => {
      await context.storageState({ path: './user.json' });
    });

    await context.close();
  });

  test('admin', async ({ browser }) => {
    const fs = require('fs');
    const storageState = JSON.parse(fs.readFileSync('./user.json', 'utf8'));

    const context: BrowserContext = await browser.newContext({ storageState });
    const newpage = await context.newPage();

    await newpage.goto('https://opensource-demo.orangehrmlive.com/');
    expect(newpage.url()).toBe('https://opensource-demo.orangehrmlive.com/web/index.php/dashboard/index');

    await newpage.getByRole('link', { name: 'Admin' }).click();
    await newpage.getByRole('button', { name: ' Add' }).click();

    await browser.close();
  });

});
```