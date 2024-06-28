## Runners

| Description                                      | Command                                 |
|--------------------------------------------------|-----------------------------------------|
| Initialize a new Playwright project              | `npm init playwright@latest`<br>`# or`<br>`yarn create playwright` |
| Test Runner -> Incognito window                  | `npx playwright test`                   |
| Test Runner -> UI (chromium, firefox, webkit)    | `npx playwright test --ui`              |
| Test Runner -> specific browser                  | `npx playwright test --chromium`        |
| Test Runner -> debug mode                        | `npx playwright test --debug`           |
| HTML Test Report                                 | `npx playwright show-report`            |
| Auto-code Generator                              | `npx playwright codegen`                |


## Actions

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