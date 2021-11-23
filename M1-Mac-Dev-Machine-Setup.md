**WORK IN PROGRESS...**

# M1 Mac Dev Machine Setup

How to go from a clean M1 Mac to an RStudio IDE development machine. This will enable building and debugging RStudio Server and RStudio Desktop (both QtWebEngine and Electron flavors).

These steps can also be used on an Intel Mac; just leave out the parts annotated with (M1 Only).

## Summary of Differences from Intel Machine Setup

If you're familiar with setting up an Intel Mac for RStudio development, here are the differences:

- Homebrew package manager (https://brew.sh/) must be installed twice; once for M1, once for Intel
- Homebrew currently [doesn't install a native M1 JDK11](https://github.com/AdoptOpenJDK/homebrew-openjdk/issues/530), only an Intel JDK. This works fine, but is significantly slower in building GWT. If you want better performance for this step you can manually install an M1 JDK.
- RStudio Server and Electron desktop can be built and executed entirely M1 native
- RStudio Desktop (Qt) can only be built for Intel (Qt limitation)

## Preliminaries

- (M1 Only) Install Rosetta2 so Intel binaries will work. You will be prompted to do this when necessary, but I like to get it out of the way up front. From the terminal: `/usr/sbin/softwareupdate --install-rosetta --agree-to-license`
    - You might see a "Package Authoring Error" message when running this command. You can ignore this.
- Install the XCode command-line tools (C++ compiler and friends), from the terminal: `xcode-select --install`
- Install Qt 5.12.8 via "Download the Qt Online Installer" near bottom of https://www.qt.io/download-open-source
    - As of this writing, the installer warns that you need to install XCode and the command-line tools. You already installed the command-line tools and can ignore this erroneous warning.
    - Use the default installation folder (~/Qt)
    - Select "Custom installation" (the default)
    - On "Select Components" screen, select Archive then click Filter button, otherwise you won't see version 5.12.10
    - Find Qt 5.12.10, expand it, and select the `macOS` and `Qt WebEngine` components

## Homebrew

- Install using command shown at https://brew.sh; when it completes
    - (M1 Only) execute the two suggested commands at end of setup to ensure "brew" is on the path
- (M1 Only) Run the install command again, prefixed with `arch -x86_64` to force it to install the Intel flavor
- (M1 Only) At this point confirm (in terminal) that `which brew` points to `/opt/homebrew/bin/brew`; this is the native M1 brew and is what you normally want to use
    - (M1 Only) If /usr/local/bin is first on the path you will need to adjust your path to put /opt/homebrew/bin first

## Clone Repo

- configure "git" the way you like it
- go to https://github.com/rstudio/rstudio and clone the repo (steps below assume you cloned to ~/rstudio but that's not required)

## Install dependencies

- `cd ~/rstudio/dependencies/osx`
- `install-dependencies-osx`
- Good idea to re-run that script after each git pull (it doesn't take nearly as long on subsequent runs)

## Install JDK11 (native M1)

- M1 native JDK11 is not currently available via Homebrew; must install manually; you _can_ use an Intel JDK11, but GWT builds will take longer
- https://www.azul.com/downloads/?package=jdk
- find JDK-11 for macOS ARM 64-bit, download the `.dmg` and install it

## Building and running the Dev Server

- This is normally how you want to work; only build RStudio Desktop if you are making desktop-specific changes (fairly rare)

### RServer and RSession (native C++ components)

- `cd ~/rstudio/src`
- `mkdir build-server`
- `cd build-server`
- `cmake ../cpp -DRSTUDIO_TARGET=Server -GNinja`
- `ninja`
- `./rserver-dev` and leave it running
- code changes to the rserver process (src/cpp/server) require you to stop it, recompile with `ninja`, and run it again
- changes to the rsession process (src/cpp/session) require you to stop existing session(s), recompile, and start a new session (no need to stop the rserver)

### GWT UI (Java sources transpiled to JavaScript)

- In another terminal...
- `cd ~/rstudio/src/gwt`
- `./ant devmode`
- Once the "GWT Development Mode" window appears, and the button "Launch Default Browser" is available, load http://localhost:8787 in web browser
- You can now sign-in and run RStudio Server
- GWT code changes (src/gwt/...) will recompile on demand when you refresh the web browser

## Building RStudio Desktop (QtWebEngine)

- this can only be built for Intel; Qt itself is only available for Intel Mac
- the trick is to run the Intel version of cmake when generating the build
- `mkdir ~/rstudio/src/build-desktop`
- `cd ~/rstudio/src/build-desktop`
- `/usr/local/bin/cmake ../cpp -DRSTUDIO_TARGET=Desktop -GNinja`
- `ninja`

### Running RStudio Desktop

- cd `~/rstudio/src/gwt`
- `./ant desktop`
- Once the "GWT Development Mode" window appears...
- `cd ~/rstudio/src/build-desktop`
- `./rstudio-dev`

## Electron Desktop

The Electron desktop can be built entirely M1 native (unlike Qt desktop).

To build and execute RStudio Electron, you must have node.js and yarn installed and on the path. For this tutorial we'll install them directly via brew, but you might want to consider using the [node version manager](https://github.com/nvm-sh/nvm), as it will let you switch between different versions of node.

- `brew install node@14`
- `npm --global install yarn`

### Building Electron Desktop

In developer mode, the Electron Desktop requires you have a native build of the C++ code. So, M1 on an M1 machine, Intel on an Intel machine. Thus a Qt desktop build as described above does not meet this requirement on an M1 machine.

The most direct way is:

- `cd ~/rstudio/src`
- `mkdir build`
- `cd build`
- `cmake ../cpp -DRSTUDIO_TARGET=Electron -GNinja`
- `ninja`

For GWT, either use `ant desktop` or the results of `ant` or `ant draft`.

### Running Electron desktop

- `cd ~/rstudio/src/node/desktop`
- `yarn`
- `yarn start`

## Package Build

A "package build" is what is produced by the official build. On Mac, by default, it creates a DMG containing the Intel version of desktop, and both the Intel and M1 versions of the rsession binary.

- `cd ~/rstudio/package/osx`
- `./make-package`

To produce the Electron package:

- `./make-package --rstudio-target=Electron`