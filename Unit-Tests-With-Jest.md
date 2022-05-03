Unit testing with Jest can help you test the basic functionality of your code. This page will guide you through installing Jest on your local machine and give you a few pointers on writing your first Jest test. For more information, consult the official documentation at https://jestjs.io/.

# Getting Started/Installation

Note: This section assumes you have [npm](https://nodejs.org/) installed and are using [Visual Studio Code](https://code.visualstudio.com/). 

To install Jest, run `npm install --save-dev jest`. 
You will likely also need JSDom for interacting with web elements, which can be installed with `npm install --save-dev jest-environment-jsdom`.

# Writing Jest Tests

Jest test files should be placed in the `__tests__` folder of our repository and end with `.test.js`.

If the file/code you wish to test interacts with the DOM, you will want to include the following header to load in an HTML file:

```
/**
 * @jest-environment jsdom
 */
const fs = require("fs");
window.document.body.innerHTML = fs.readFileSync(PATH_TO_HTML_FILE_FROM_ROOT_DIRECTORY);
```
Please note that the path specified in `fs.readFileSync()` is relative to the current working directory and not the file. In order for these tests to run properly on our build pipeline, please write these paths starting from the root directory (e.g. `./src/subfolder/file.html`). 

Test suites in Jest are defined in `describe(NAME_OF_TEST_SUITE, () => { // tests })` blocks. Within these, you may write [setup/teardown code](https://jestjs.io/docs/setup-teardown). Individual tests are defined in `test(NAME_OF_TEST, () => { // test })` blocks using `expect` assertions (more info [here](https://jestjs.io/docs/expect)).

# Running Jest tests locally

Once you have your tests written, navigate to the root of the directory (`cse112-sp22-group13`) and run `npm test`. If you have installed Jest correctly, you should see a display in your console that should look like this:

![image](https://user-images.githubusercontent.com/54968828/166407858-dde73bce-1758-45da-9d8c-e133cac4dfea.png)

# General Tips

* A useful Jest feature is mocking functions, which you may read up on [here](https://jestjs.io/docs/mock-functions). For a brief summary, mock functions allow you to create custom function implementations for the purpose of testing and capture function calls. `jest.spyOn()` is also useful for this purpose.
* Jest does not work well with localStorage (as far as I can tell, you need to create a fake localStorage for it to interact with). As such, it is recommended that you test code interacting with localStorage with Puppeteer instead.
* As we have limits on our API calls, it is not recommended that you test API fetching with Jest.