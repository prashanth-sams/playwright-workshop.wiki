## Why Playwright?

### Speed
- Playwright is modern and faster than Selenium due to its clean architecture
  - Selenium uses WebDriver remote control interface which enables introspection and control of user agents
  - Playwright uses Chrome Driver Protocol (CDP) [uses Chrome DevTool protocol like Selenium but Playwright is built better]
- Playwright has native parallel execution support
- Playwright has the native auto-waiting mechanism unlike Selenium

## Tips
- By default, the headless mode is enabled
- By default, the global wait is set to 30 seconds
- Some of the objects are deprecated
- Install `Playwright Test for VSCode` plugin as VS Code Test Runner
