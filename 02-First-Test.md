## FirstTest.spec.js
* First we need to import the `test`, `expect` variables from playwright library
* Then the `test` blocks need to have the code for automating the flow.
* It will execute all the tests by default, if we want to run a specific test then use `test.only()`

<pre>
const { test, expect } = require("@playwright/test");

test("Bank Of Braavos Test", async ({ browser }) =&gt; {
  //we can inject proxy settings, cookies etc
  const context = await browser.newContext();
  const page = await context.newPage();
  await page.goto("https://bankofbraavos.github.io/");
  const title = await page.title();
  await expect(page).toHaveTitle("Bank Of Braavos");
});

test("Google Search Test", async ({ page }) =&gt; {
  //If we simply need a browser, then directly we can use page.
  await page.goto("https://www.google.com/");
  const title = await page.title();
  await expect(page).toHaveTitle("Google");
});

</pre>

## playwright.config.js
<pre>
/**
 * @see https://playwright.dev/docs/test-configuration
 */
const config = {
  testDir: './tests',
  timeout: 30 * 1000,
  expect: {
    timeout: 5000
  },
 
  reporter: 'html',
  
  use: {
     browserName: 'chromium',
     headless: false
  },
};

module.exports = config;
</pre>

## Test Execution
* For running the test via terminal use the command - `npx playwright --headed`
* For fetching the test execution report use the command ` npx playwright show-report`
* We can have the commands under scripts in `package.json` file also.
<pre>
"scripts": {
    "test":"playwright test --headed",
    "posttest": "playwright show-report"
  },
</pre>
