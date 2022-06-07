Testing your code can help you make sure it is running as expected and is an important part of the build pipeline. This page will guide you through the necessary steps towards writing your first tests with Mocha for unit tests and Jest-Puppeteer for E2E tests. For a comprehensive view of our CI/CD workflows, check out our diagram [here](https://github.com/cse112-sp22-group13/cse112-sp22-group13/blob/docs/admin/cipipeline/pipeline.drawio.png).

# Getting Started/Installation

Note: This section assumes you have [npm](https://nodejs.org/) installed and are using [Visual Studio Code](https://code.visualstudio.com/). 

To install the necessary packages, run `npm install` from the root directory.

# Unit Testing with Mocha

Unit tests are lightweight tests intended to verify the functionality of single functions. We are using the Mocha framework for unit testing functions that do not interact with browser-based functionality (e.g. no DOM interaction).

## Writing Unit Tests

Mocha unit test files should be placed in the `/tests/unit/` folder of our repository and end with `.test.js`.

At the top level of your file, you must include the lines:

```
import assert from "assert";
import { functionToTest1, functionToTest2 } from "relative/path/to/function/file";
```

where `functionToTest1, functionToTest2, ...` are the functions being called in unit tests and `"relative/path/to/function/file"` is the relative path to the file where the functions are located.

Test suites are defined in `describe(NAME_OF_TEST_SUITE, () => { // tests })` blocks. Individual tests are defined in `it(NAME_OF_TEST, async () => { // test })` blocks using `assert()` assertions (more info [here](https://nodejs.org/api/assert.html)). The `async` keyword is used when testing asynchronous functions; it may be removed if the functions called are synchronous.

## Running Unit Tests Locally

Once you have your tests written, navigate to the root of the directory (`cse112-sp22-group13`) and run `npm run test`. If you have installed everything correctly, you should see a display in your console that should look like this:

![image](https://user-images.githubusercontent.com/54968828/172253994-0bee1943-27c6-4374-bd20-10f10b295e79.png)

If any tests are failing, make sure your code is running as expected and that the tests are valid!

## General Tips

* Any functions that interact with a browser/DOM should be tested with E2E tests.
* As we have limits on our API calls, it is not recommended that you test API fetching with testing frameworks.

# E2E Testing with Jest-Puppeteer

E2E tests simulate the user experience by going through the steps of interacting with the app. We are using Jest-Puppeteer for E2E testing with expected site functionality.

## Writing E2E Tests

Jest-Puppeteer E2E test files should be placed in the `/tests/e2e/` folder of our repository and end with `.test.js`.
If your tests take more than 5 seconds to run, include the following lines at the start of your test file to change the maximum timeout:

```
jest.useRealTimers();
jest.setTimeout(timeInMS);
```
where `timeInMS` is the maximum timeout in milliseconds (default: 5000).

Test suites are defined in `describe(NAME_OF_TEST_SUITE, () => { // tests })` blocks. Individual tests are defined in `it(NAME_OF_TEST, async () => { // test })` blocks using `expect()` assertions (more info [here](https://jestjs.io/docs/expect)). The `async` keyword is used when testing asynchronous functions; it may be removed if the functions called are synchronous.

## Running E2E Tests Locally

Once you have your tests written, navigate to the root of the directory (`cse112-sp22-group13`) and run `npm run e2e-test`. If you have installed everything correctly, you should see a display in your console similar to the unit testing one, but with your E2E test suites.

If any tests are failing, make sure your code is running as expected and that the tests are valid!

## General Tips

* Make sure to use `await` for all `page.fn()` function calls.
* If having trouble debugging, `page.screenshot()` is useful for verifying that you are on the right part of your app/seeing what is happening in the runtime.