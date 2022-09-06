## 1. Setup Playwright
* Create a folder for the project e.g `playwright-demo`
* Open the terminal and execute the command `npm init playwright`
* It will ask the below questions and we can select the options
<pre>
√ Do you want to use TypeScript or JavaScript? · JavaScript
√ Where to put your end-to-end tests? · tests 
√ Add a GitHub Actions workflow? (y/N) · false
</pre>
* That's it, it will install playwright and also create the folder structure.

## 2. Directory Structure
* `tests` - All the spec files need to be placed here.
* `package.json` - Has the dependencies required for the project
* `playwright.config.js` - The file that has all the test configuration information.

## 3. Playwright config file
* `testDir: './tests'` - specifies the directory where all the tests are available.
* `timeOut: 30*1000` - specifies the maximium time a test can run for
* `expect: {timeOut:5000}` - Maximum time to wait for the expect condition validation
* `reporter: html` - The test html report
* `use: { browsername: 'chromium'}` - The use block specifies the browser to be used etc.

 
