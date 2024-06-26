## Wait for new popup and validate URL
```
const currentPage = await page.waitForEvent('popup');
await expect(currentPage).toHaveURL("https://www.google.com/");
```
