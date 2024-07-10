## Runners

| Description                                      | Command                                 |                                         |
|--------------------------------------------------|-----------------------------------------|-----------------------------------------|
| Initialize a new Playwright project              | `npm init playwright@latest`<br>`# or`<br>`yarn create playwright` |   ✅   |
| Test Runner -> Incognito window                  | `npx playwright test`                   |   ✅   |
| Test Runner -> Parallel Test                     | `npx playwright test --workers 2`       |   ✅   |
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
| Check a checkbox | `await page.check('input#checkbox'); // check a checkbox`<br>`await page.check('input[type="checkbox"]#checkboxOption'); // check a checkbox`<br>`await page.check('input[type="radio"]#radioOption'); // select a radio button` |
| Uncheck a checkbox | `await page.check('input#checkbox'); // uncheck a checkbox`<br>`await page.check('input[type="checkbox"]#checkboxOption'); // uncheck a checkbox`<br>`await page.check('input[type="radio"]#radioOption'); // unselect a radio button` |
| Upload a file | `await page.setInputFiles('input[type="file"]#fileInput', 'path/to/your/file.txt');` |
| Navigate to a URL               | `await page.goto('http://example.com');`<br>`await page.goto('http://example.com', { waitUntil: 'domcontentloaded' });`    |   ✅   |
| Page reload | `await page.reload();` |   ✅   |
| Navigate back in history | `await page.goBack();` |   ✅   |
| Navigate forward in history | `await page.goForward();` |   ✅   |
| Title of the page | `await page.title();` |   ✅   |
| Full page screenshot               | `await page.screenshot({ path: 'screenshot.png', fullPage: true });` |   ✅   |
| Viewport screenshot (visible area) | `await page.screenshot({ path: 'screenshot.png' });` |   ✅   |
| Element screenshot | `await page.locator('.header').screenshot({ path: 'screenshot.png' });` |   ✅   |
| Wait for the page to load | `await page.waitForLoadState('load');` |   ✅   |
| Wait for a timeout              | `await page.waitForTimeout(3000); // sleep for 3 seconds`          |   ✅   |
| Wait for an element to be visible            | `await page.waitForSelector('.po'); 🔺`<br>`await page.waitForSelector('.po', { state: 'visible', timeout: 10000 });`<br>`await page.locator('.header').waitFor({ state: 'visible', timeout: 10000 });`   |   ✅   |
| Wait for an element to be hidden            | `await page.waitForSelector('.po', { state: 'hidden', timeout: 10000 }); 🔺`<br>`await page.locator('.header').waitFor({ state: 'hidden', timeout: 10000 });`   |   ✅   |
| Wait for an element to be present in DOM            | `await page.waitForSelector('.po', { state: 'attached', timeout: 10000 }); // it is not necessary for an element to be visible in DOM 🔺`<br>`await page.locator('.header').waitFor({ state: 'attached', timeout: 10000 });`   |   ✅   |
| Wait for an element to disappear            | `await page.waitForSelector('.po', { state: 'detached', timeout: 10000 }); // wait until an element is removed from the DOM 🔺`<br>`await page.locator('.header').waitFor({ state: 'detached', timeout: 10000 });`   |   ✅   |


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

### URL contain/should
```
await expect(page).toHaveURL('Expected URL'); 🔺
expect(page.url()).toContain('https://www.google.com/');
expect(page.url()).toBe('https://www.google.com/');
expect(page.url()).toEqual('https://www.google.com/');
```

### URL not contain/should
```
expect(page.url()).not.toBe('https://www.google.com/');
expect(page.url()).not.toContain('https://www.google.com/');
expect(page.url()).not.toEqual('https://www.google.com/');
```

### Title validation
```
await expect(page).toHaveTitle('Expected Title'); 🔺
expect(await page.title()).toBe('Expected Title');
```

### Text validation in the page source
```
const pageContent = await page.content();
expect(pageContent).toContain('Expected Text');
expect(pageContent.includes('Expected Text')).toBe(true);
```

### Element Text contains/should
```
await expect(page.locator('.header')).toHaveText('Expected Text'); 🔺
expect(await page.textContent('.header')).toContain('Expected Text');

expect(await page.isVisible('text="Button Text"')).toBe(true);
```

### Element is visible / is present?
```
expect(await page.isVisible('.header')).toBe(true); 🔺

expect(await page.locator('.header').isVisible()).toBe(true);
expect(await page.locator('.header').count() > 0).toBe(true);
```

### Element is Hidden?
```
expect(await page.locator('.header').isHidden()).toBe(true);
```

### Element is Checked?
```
expect(await page.locator('.header').isChecked()).toBe(true);
```

### Element is Enabled?
```
expect(await page.locator('.header').isEnabled()).toBe(true);
```

### Element is Disabled?
```
expect(await page.locator('.header').isDisabled()).toBe(true);
```

### Element is Editable?
```
expect(await page.locator('.header').isEditable()).toBe(true);
```

## Tweaking Playwright Tests

### Skip Tests
```
test.skip();
```
### Skip Tests with conditions
```
test.skip(browserName === 'firefox', 'This test is not yet supported in firefox');
```
### Test Steps
```
test('your test name', async ({ browser }) => {
    test.step('your step name', async () => {
        ...
    });
});
```

## Selectors


### Text Selectors
Locate elements by their text content

#### Full-text match
```
await page.click('text="Button Text"');
await page.locator('text=Button Text').click();
```

#### Partial text match
```
await page.click('text=Button ');
await page.locator('text=Button ').click();
```

Other ways to locate text...

| Description                     | Command                          |                                         |
|---------------------------------|----------------------------------|-----------------------------------------|
| Locate with text using method | `await page.getByText('Button Text').click();` |   ✅   |
| Locate with XPath selectors | `await page.click('//*[text()="Button Text"]');`<br>`await page.locator('//*[text()="Button Text"]').click();` |   ✅   |
| Locate with CSS selectors | `await page.click('button.my-class:text("Button Text")');`<br>`await page.locator('button.my-class:text("Button Text")').click();` |   ✅   |

### CSS Selectors
```
await page.click('[type="submit"]');
await page.locator('[type="submit"]').click();
```

#### Locate Element using text
```
await page.click('button.class:text("Button Text")');
await page.locator('button.class:text("Button Text")').click();
```



### XPath Selectors
```
await page.click('//button[@type="submit"]');
await page.locator('//button[@type="submit"]').click();
```

### Role Selectors
```
```

### Combining Selectors
```
```

### nth-Child Selectors
```
```

## Locator Methods

| Description                     | Command                          |                                         |
|---------------------------------|----------------------------------|-----------------------------------------|
| getAttribute |  |
| getByAltText |  |
| getByLabel |  |
| getByPlaceholder |  |
| getByRole |  |
| getByTestId |  |
| getByText | `await page.getByText('Button Text').click();` |   ✅   |
| getByTitle |  |


## Miscellaneous
#### Page Load
```
await page.goto('/', { waitUntil: 'domcontentloaded' });
await page.waitForLoadState('load');
```

#### Test Modes
Add the below snippet on top of your spec file to execute tests of that specific file to run in a serial mode. Avoid using `page.goto('..');` in your test module while running in serial mode.
```
test.describe.configure({ mode: 'serial' });
```
Add the below snippet on top of your spec file to execute tests of that specific file to run in a parallel mode. Use `page.goto('..');` in your test module while running in parallel mode.
```
test.describe.configure({ mode: 'parallel' });
```