## Runners

| Description                                      | Command                                 |                                         |
|--------------------------------------------------|-----------------------------------------|-----------------------------------------|
| Initialize a new Playwright project              | `npm init playwright@latest`<br>`# or`<br>`yarn create playwright` |   ✅   |
| Test Runner -> Incognito window                  | `npx playwright test`                   |   ✅   |
| Test Runner -> UI (chromium, firefox, webkit)    | `npx playwright test --ui`              |   ✅   |
| Test Runner -> specific browser                  | `npx playwright test --chromium`        |   ✅   |
| Test Runner -> debug mode                        | `npx playwright test --debug`           |   ✅   |
| HTML Test Report                                 | `npx playwright show-report`            |   ✅   |
| Auto-code Generator                              | `npx playwright codegen`                |   ✅   |


## Actions

### Generic Actions

| Description                     | Command                          |                                         |
|---------------------------------|----------------------------------|-----------------------------------------|
| Click element                           | `await page.locator('form i').click();`<br>`await page.click('form i');`    |   ✅   |
| Click first element             | `await page.locator('form i').first().click();`<br>`await page.click("form i >> nth=0");`               |   ✅   |
| Click specific element          | `await page.locator('form i').nth(3).click();`<br>`await page.click("form i >> nth=3");`                |   ✅   |
| Double click element                           | `await page.locator('form i').dblclick();`<br>`await page.dblclick('form i');`    |   ✅   |
| Enter text                      | `await page.locator('input#ExampleInput').fill('your text');`<br>`await page.fill('input#ExampleInput', 'your text');`             |   ✅   |
| Type into input field (deprecated)                      | `await page.locator('input#ExampleInput').type('your text');`<br>`await page.type('input#ExampleInput', 'your text');`             |   ✅   |
| Press key(s) with element                 | `await page.press('input#ExampleInput', 'Enter');`<br>`await page.locator('input#ExampleInput').press('Enter')`<br>`await page.locator('input#ExampleInput').press('Tab')`<br>`await page.locator('input#ExampleInput').press('ArrowDown')`<br>`await page.locator('input#ExampleInput').press('Shift+ArrowRight')`     |   ✅   |
| Press a specific key | `await page.keyboard.press('KeyA');`<br>`await page.keyboard.press('A');` |   ✅   |
| Press a combination of keys     | `await page.keyboard.press('Meta+ArrowDown');`<br>`await page.keyboard.press('Meta+ArrowUp');` |   ✅   |
| Select an option | `await page.selectOption('select#exampleDropdown', 'optionValue');`<br>`await page.selectOption('select#exampleDropdown', { label: 'Option Label' });`<br>`await page.selectOption('select#exampleDropdown', { index: 1 });` |
| Hover over an element | `await page.locator('button#exampleButton').hover();`<br>`await page.hover('button#exampleButton')` |
| Wait for an element             | `await page.waitForSelector('form i');`<br>`await page.waitForSelector('form i', { state: 'visible', timeout: 10000 });`<br>`await page.waitForSelector('form i', { state: 'hidden', timeout: 10000 });`<br>`await page.waitForSelector('form i', { state: 'attached', timeout: 10000 });`<br>`await page.waitForSelector('form i', { state: 'detached', timeout: 10000 });`   |
| Check a checkbox | `await page.check('input[type="checkbox"]#exampleCheckbox');`<br>`await page.locator('input[type="checkbox"]#exampleCheckbox').check();`<br>`const isChecked = await page.isChecked('input[type="checkbox"]#exampleCheckbox'); console.log(``Checkbox is checked: ${isChecked}``);` |
| Uncheck a checkbox | `await page.uncheck('input[type="checkbox"]#exampleCheckbox');`<br>`await page.locator('input[type="checkbox"]#exampleCheckbox').uncheck();`<br>`const isUnchecked = await page.isUnchecked('input[type="checkbox"]#exampleUncheckbox'); console.log(``Checkbox is unchecked: ${isUnchecked}``);` |
| Upload a file | `await page.setInputFiles('input[type="file"]#fileInput', 'path/to/your/file.txt');` |
| Navigate to a URL               | `await page.goto('http://example.com');`    |   ✅   |
| Page reload | `await newpage.reload();` |   ✅   |
| Navigate back in history | `await newpage.goBack();` |   ✅   |
| Navigate forward in history | `await newpage.goForward();` |   ✅   |
| Wait for the page to load completely | `await page.waitForLoadState('load');` |   ✅   |
| Title of the page | `await page.title();` |   ✅   |
| Take a full page screenshot               | `await page.screenshot({ path: 'screenshot.png', fullPage: true });` |
| Take a screenshot of a specific element | `const element = await page.$('selector-for-element'); if (element) { await element.screenshot({ path: 'element-screenshot.png' }); }` |
| Take a screenshot of the viewport (visible area) | `await page.screenshot({ path: 'viewport-screenshot.png' });` |
| Wait for a timeout              | `await page.waitForTimeout(3000);`          |   ✅   |

### Take Screenshot on Failure
```

```

### Fixture
```

```

### Bypass Authentication through Cookies
```
await browser.contexts().forEach(async context => {
  await context.storageState({ path: './user.json' });
});
```

Incorporate the previously saved cookies into your test.
```
const fs = require('fs');
const storageState = JSON.parse(fs.readFileSync('./user.json', 'utf8'));

const context: BrowserContext = await browser.newContext({ storageState });
const newpage = await context.newPage();
```

### Print Console
```
console.info('text:', text);
console.info('print me!');

console.log('print me!');
```

### Handle conditions with Dynamic platform
```
const isMac = process.platform === 'darwin';
console.log('isMac:', isMac);
await page.getByPlaceholder('Username').press(isMac ? 'Meta+A' : 'Control+A');
```

## Validation

### URL contains/should
```
expect(page.url()).toContain('https://www.google.com/');
expect(page.url()).toBe('https://www.google.com/');
expect(page.url()).toEqual('https://www.google.com/');
```

### URL not contains/should
```
expect(page.url()).not.toBe('https://www.google.com/');
expect(page.url()).not.toContain('https://www.google.com/');
expect(page.url()).not.toEqual('https://www.google.com/');
```

### Title validation
```
expect(await newpage.title()).toBe('OrangeHRM');
```

### Text is present in the pagesource
```
```

### Element Text contains/should
```
```

### Element visibility
```
```

### Element isPresent
```
```

### Element until disappear
```
```

## Selectors

### Text
#### click with text
```
await page.click('text="Button Text"');
```
