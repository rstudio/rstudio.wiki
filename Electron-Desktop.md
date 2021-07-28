DRAFT: Work in progress (Gary)

# Background

As discussed in [Understanding the Architecture](https://github.com/rstudio/rstudio/wiki/A-Beginner's-Guide-to-Writing-RStudio-IDE-Features#understanding-the-architecture), RStudio is a single-page web application.

RStudio Server (and Workbench) is loaded via a web browser pointed at the server; RStudio Desktop is displayed in what is essentially a custom Chromium-based web browser and a local server in one. Currently this is built using QtWebEngine (the sources live in `src/cpp/desktop`).

The Electron desktop (under development) replaces QtWebEngine with Electron. The sources live in `src/node/desktop`; it is written primarily in TypeScript.

The majority of the user interface (the JavaScript-based single-page application shown inside the window frame) is built from the exact same sources (Java/GWT transpiled to JavaScript) as existing RStudio Desktop and RStudio Server. The same is true for the `rsession.exe` code (C++/R).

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
    yarn.lock
```
   
The Electron code partially mirrors the structure of the C++ version. Code needed from the shared `core` C++ project has been rewritten, and lives under `core`. The bulk of the desktop code is in `main`, named for fact it runs in the `main` Electron process and can leverage the node.js runtime (bundled with Electron).

The `renderer` folder contains a relatively small amount of code that runs in the Electron renderer process (same process where Chromium runs) via a `preload` script and facilitates communication between the single-page app (aka RStudio's GWT code) and the desktop code running in the `main` process. The Electron app is locked down as recommended by latest Electron guidance, with 

More on Electron process model and preload scripts here: https://www.electronjs.org/docs/latest/tutorial/process-model

## Unit Tests

Unit tests are written using [Mocha](https://mochajs.org/) with the [Chai Assertion Library](https://www.chaijs.com/) and the [SinonJS mocking library](https://sinonjs.org/).

To run all unit tests, use `yarn test`. To run a subset of tests, prefix the test's description (or test group description) with "WIP " and run with `yarn testwip` and only those tests with be run.

To see test coverage, use `yarn testcover`.


## References

* https://www.electronjs.org
