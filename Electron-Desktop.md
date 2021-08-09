* [Background](#background)
* [Dependencies](#dependencies)
* [Source Code Organization](#source-code-organization)
* [Coding Conventions](#coding-conventions)
* [Error Handling](#error-handling)
* [Unit Tests](#unit-tests)
* [Integration Tests](#integration-tests)
* [Command Summary](#command-summary)
* [Running Without Full Dev Environment](#running-without-full-dev-environment)
* [Builds](#builds)

# Background

As discussed in [Understanding the Architecture](https://github.com/rstudio/rstudio/wiki/A-Beginner's-Guide-to-Writing-RStudio-IDE-Features#understanding-the-architecture), the RStudio IDE is a single-page web application.

RStudio Server (and Workbench) is loaded via a web browser pointed at the server; RStudio Desktop is displayed in what is essentially a custom Chromium-based web browser and local server in one. Currently this is built using QtWebEngine (the sources live in `src/cpp/desktop`).

The Electron desktop (under development) replaces QtWebEngine with Electron. The sources live in `src/node/desktop`; it is written primarily in TypeScript.

The majority of the user interface (the JavaScript-based single-page application shown inside the window frame) is built from the exact same sources (Java/GWT transpiled to JavaScript) as existing RStudio Desktop and RStudio Server. The same is true for the `rsession.exe` code (C++/R).

# Dependencies

To build and run the Electron desktop from the ground up, a full RStudio development environment is needed (Qt is not needed, though), and you need to have built the native components such as "rsession" and run the GWT compiler (or have `ant desktop` running).

There is a way to create a runnable build of the Electron Desktop without the full dev stack, see [Running Without Full Dev Environment](https://github.com/rstudio/rstudio/wiki/Electron-Desktop#running-without-full-dev-environment-mac-only). This can be used for authoring [integration tests](https://github.com/rstudio/rstudio/wiki/Electron-Desktop#integration-tests).

The Electron components only require that you have `yarn` and `node.js` installed and on the path. The version of `yarn` installed by the dependency scripts is fine. Recommend using the current LTS version of [node.js](https://nodejs.org/en/), currently 14.x. This isn't strictly necessary but it does match the version bundled with Electron. Consider using a [node version manager](https://github.com/nvm-sh/nvm) if you need to maintain multiple versions.

To install the npm packages, go into `src/node/desktop` and run `./scripts/update-yarn`. You can also just run `yarn` but this will pull down a larger set of components (via Playwright) than necessary. Harmless, but takes a bit longer.

# Source Code Organization

```
src/node/desktop
    html/         (static HTML files used to show status before core UI has loaded)
    src/
        core/     (utilities ported from C++ src/cpp/core and shared_core)
        main/     (main process code ported from src/desktop)
        renderer/ (renderer process bridge code, see below)
    test/
        int/      (integration tests using Playwright and mocha.js)
        unit/     (unit tests using mocha.js)
    scripts/      (build-time/dev tools)
    package.json
    tsconfig.json
    .eslintrc.js
    yarn.lock
```
   
The Electron code mirrors the structure of the C++ version.

Code needed from the shared `core` C++ project has been rewritten, and lives under `core`. Nothing in `core` should depend on Electron, but can depend on node.js. This will make it easier to reuse this core code in other node.js-based projects in the future.

Code in `core` should always have unit tests.

The bulk of the desktop code is in `main`, named for fact it runs in the `main` Electron process and can leverage the node.js runtime (bundled with Electron).

The `main` code should have unit tests when possible, but by its nature some of it is better served with integration tests.

The `renderer` folder contains a relatively small amount of code that runs in the Electron renderer process (same process where Chromium runs) via a `preload` script and facilitates communication between the single-page app (aka RStudio's GWT code) and the desktop code running in the `main` process. The Electron app is locked down as recommended by latest Electron security guidance, with Context Isolation enabled, Remote Module disabled, and node integration disabled for the renderer process. 

More on Electron process model and preload scripts here: https://www.electronjs.org/docs/latest/tutorial/process-model

# Coding Conventions

The coding style is defined via an ESLint configuration, and we require a clean `yarn lint` result for all commits. If using an editor such as VSCode, you should configure it to use ESLint as the code linter and formatter.

# Error Handling

General guidance:

* exported functions/methods should not throw exceptions as a way to indicate potential runtime errors; an exception should generally mean there's a code issue that needs to be fixed
* code internal to modules can use exceptions and try/catch if desired, but they should not "escape" from the module
* be aware that third-party APIs may use exceptions to indicate errors; any synchronous node.js API that talks to the system (e.g. filesystem or child_process) should be assumed to throw; async APIs generally use callbacks instead, but read the docs (or the source code) to be sure
* when throwing, always throw an `Error` or subclass of `Error`
* when catching, it seems common practice to assume it is safe to have received an `Error`
* for a function that returns success/failure (where something interesting may be returned for the error case) define the function as returning the type `Err` (from `err.ts`), and either return an `Error` or `success()`
* for a function that returns a result, but could return an error, use the `Expected<>` pattern in `expected.ts`
* use async code if it makes sense; be aware of the differences in style needed when using `Promises` directly via `.then.catch` versus the `await` keyword

# Unit Tests

Unit tests are written using [Mocha](https://mochajs.org/) with the [Chai Assertion Library](https://www.chaijs.com/) and the [SinonJS mocking library](https://sinonjs.org/).

To run all unit tests, use `yarn test`. To run a subset of tests, prefix the test's description (or test group description) with "WIP" and run with `yarn testwip` and only those tests with be run.

To see test coverage, use `yarn testcover`.

# Integration Tests

Integration tests run the full application, driving the UI using the [Playwright framework](https://playwright.dev/). Run via `yarn testint`, or use `yarn testintwip` to run tests prefixed with "WIP". Mocha and Chai are also used when writing integration tests, and for reporting test results.

# Command Summary

Consult `package.json` for the full list of available `yarn` commands. Most commonly used are:

* `yarn start` -- build and start the desktop application (TypeScript components only)
* `yarn lint` -- run eslint against all sources; we maintain zero errors and warnings at all times
* `yarn test` -- run unit tests
* `yarn testint` -- run integration tests
* `yarn clean` -- delete build output and package output

You can pass command-line arguments to the IDE via `yarn start`, for example: `yarn start --log-level=debug` to see more logging.

# Running Without Full Dev Environment

You still need `yarn` and `node.js` as described earlier, and `git` and `R` itself, but not the C++ or Java tools.

## Mac
* clone the rstudio repo (for this example, assuming to `~/rstudio`)
* install a recent daily build of `RStudio.app` to `/Applications`
* in the `~/rstudio/src/node/desktop` folder, run `./scripts/update-yarn`
* then `./scripts/mac-package`

This will build and package RStudio.app, pulling in the non-Electron bits from the RStudio.app in /Applications. When done, it will display a Finder window where you can run RStudio.app. You can also run via `./scripts/mac-package --start`.

Once done, you can run the integration tests via `yarn testint` and it will use the package build.

## Windows
* clone the rstudio repo (for this example, assuming to `~/rstudio`)
* install a recent daily build of `RStudio.exe` to default location in `Program Files`
* in the `~/rstudio/src/node/desktop` folder, run `./scripts/update-yarn`
* then `yarn win-package`

This will build and package RStudio for Windows, pulling in the non-Electron bits from the installed daily build. The result is in:

`~rstudio\src\node\desktop\package\RStudio-win32-x64\RStudio.exe`

# Builds

Not yet producing official builds. Soon!