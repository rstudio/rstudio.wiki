## Using Vagrant

This page is intended to help you configure your own machine for RStudio development. If you'd prefer an isolated development environment in a preconfigured virtual machine, you can use our Vagrant configuration script to create one (see [[RStudio Development]] for details). 

## Installing R

On all platforms you need to install a version of R to target development against (RStudio is compatible with R version 2.11.1 or later). The following are links to the installers for current, older, and development versions of R for all supported platforms.

### Linux (Source)

- [Current version](http://cran.rstudio.com/)
- [Older versions](http://cran.rstudio.com/src/base/R-2/)
- [Development versions](http://cran.rstudio.com/Software/R/)

### Mac OS X

- [Current version](http://cran.rstudio.com/bin/macosx/)
- [Older versions](http://cran.rstudio.com/bin/macosx/old/)
- [Development versions](http://http://r.research.att.com/)

### Windows

- [Current version](http://cran.rstudio.com/bin/windows/base/)
- [Older versions](http://cran.rstudio.com/bin/windows/base/old/)
- [Development version (patched)](http://cran.rstudio.com/bin/windows/base/rpatched.html)
- [Development version (future)](http://cran.rstudio.com/bin/windows/base/rdevel.html)

## Additional Dependencies (Linux)

### gcc version
Note that RStudio does not currently compile on Linux with `gcc` version 4.8 or newer. Ubuntu ships with `gcc` 4.8 starting in Ubuntu 13.10.

Run `gcc --version` to see what version is on your system. On most systems, you can install `gcc` 4.7 (e.g. on Debian-based systems `apt-get install gcc-4.7` and then `apt-get install g++-4.7`) side-by-side with the newer compiler. Then you must ensure 4.7 is the default compiler. This must be done before running the following scripts.

Also, on Debian platforms you must manually select and install an OpenJDK, the Ubuntu/Debian script does not do it. For example, you could do `apt-get install openjdk-8-jdk`. 

### Install Linux Dependencies

On Linux all dependencies can be installed installed using the scripts in:

```text
rstudio/
  dependencies/
    linux/
```

There is a separate script for systems with debian, yum, or zypper based package management. For example, to install dependencies for debian systems:

```text
./install-dependencies-debian
```

## Additional Dependencies (Mac OS X)

### C/C++ Tools

The C/C++ development tools required RStudio development can be obtained by installing the Command Line Tools for XCode. You can do this one of two ways. Either:

1. Download and install XCode from the Mac AppStore: [http://itunes.apple.com/us/app/xcode/id497799835?mt=12](http://itunes.apple.com/us/app/xcode/id497799835?mt=12)
2. Within XCode go to **Preferences : Downloads** and install the Command Line Tools

Or alternatively (for a smaller download size):

1. Register as an Apple Developer (free) here: [https://developer.apple.com/programs/register/](https://developer.apple.com/programs/register/)
2. Download the Command Line Tools for XCode appropriate for the version of OS X you are running from here: [https://developer.apple.com/downloads/](https://developer.apple.com/downloads/)

### Other Dependencies

You should install the latest version of CMake from here:

- [CMake Download](http://www.cmake.org/cmake/resources/software.html)

Finally, you can install the remaining dependencies (including the Boost C++ libraries) using the script at:

```text
rstudio
   dependencies
      osx
```

You should switch to this directory and then execute:

```text
./install-dependencies-osx
```

#### OpenSSL

If you're on OS X El Capitan (10.11) or newer, you'll also need to install the OpenSSL development headers, as these have been [removed in recent versions of OS X](https://lists.apple.com/archives/macnetworkprog/2015/Jun/msg00025.html). If you have [Homebrew](http://brew.sh/), you can install them like this:

```text
brew install openssl
```

or you can [compile OpenSSL yourself](https://apple.stackexchange.com/questions/221587/how-to-make-a-clean-install-of-openssl-on-el-capitan). 

## Additional Dependencies (Windows)

### Qt SDK

Currently, we build against Qt 5.4.1 -- you can download this from the Qt website at:

[http://download.qt.io/archive/qt/5.4/5.4.1/qt-opensource-windows-x86-mingw491_opengl-5.4.1.exe](http://download.qt.io/archive/qt/5.4/5.4.1/qt-opensource-windows-x86-mingw491_opengl-5.4.1.exe)

You should download and install this to the default location on your system (`C:/Qt/Qt5.4.1`).

### Rtools

In the past, RStudio used the MinGW toolchain packaged with Qt for compilation of C / C++ code; however, RStudio now instead uses [Rtools 3.3](https://cran.r-project.org/bin/windows/Rtools/) to ensure compatibility with versions of R built with the newer Rtools toolchain. Running the dependency script at:

    dependencies/windows/install-dependencies.cmd

should be sufficient to ensure that Rtools is installed in the RStudio source tree. After this, you should be able to successfully open the `src/CMakeLists.txt` file within Qt Creator, and build RStudio on Windows.

### CMake

You should install the latest version of CMake from here: [CMake Download](http://www.cmake.org/cmake/resources/software.html)

**NOTE**: You should choose the "Add to system path" option during the installation.
**NOTE**: On Windows, the build servers use [CMake 2.8.12.2](http://www.cmake.org/files/v2.8/cmake-2.8.12.2-win32-x86.exe); if you encounter problems when using the latest version of CMake when attempting to build RStudio, you should fall back to this version.

### Java Tools

In order to build the RStudio client GWT code, you need a JDK as well as the Ant build tool. You can install these tools from the following URLs:

- [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
- [http://code.google.com/p/winant](http://code.google.com/p/winant)

### Installer Tools

If you want to build RStudio installers for Windows, you should also install the Nullsoft Installer System (NSIS) from here: [http://nsis.sourceforge.net](http://nsis.sourceforge.net)

### Other Dependencies

You can install the remaining dependencies (including the Boost C++ libraries) using the script at:

```text
rstudio
   dependencies
      windows
```

You should switch to this directory and then execute:

```text
install-dependencies.cmd
```

### Updating the System Path

Building RStudio requires that the CMake, Qt, and MingGW executables be 
accessible via the system path (note that CMake should already be accessible
via the CMake installer if the "Add to system path" option was chosen during
installation). For Qt and MinGW you should ensure that the following 
additional directories are available on the path:

```text
C:\QtSDK\mingw\bin
C:\Qt\4.8.3\bin
```

Finally, you should also ensure that your R installation's bin directory is on the system path. For example:

```text
C:\Program Files\R\R-2.15.1\bin\i386
```

### Miscellaneous

- When setting up `Qt Creator` for the project, you may need to explicitly set the `gcc.exe` and `g++.exe` compilers (especially if you already have `Rtools` in your path!). Furthermore, `cmake` expects unix-style path separators (`/)` or escaped Windows-style path separators (`\\`). The following invocation should prepare RStudio for development with `Qt Creator` (assuming you followed the steps as above):

    `cmake ../cpp -G"MinGW Makefiles" -DCMAKE_C_COMPILER=C:/QtSDK/mingw/bin/gcc.exe -DCMAKE_CXX_COMPILER=C:/QtSDK/mingw/bin/g++.exe`

- Prefer installing R in the default location (ie, `C:\Program Files\R`) so that `cmake` can find it easily. Otherwise, you can try setting the `LIBR_HOME` variable to point to the R directory you wish to use.

- On launching `rstudio.exe`, you may be met with a blank screen. If this happens, first launch `rstudio.exe` by CTRL-clicking on it, and then select a 32-bit flavor of R. After this, the invocation `desktop\rstudio.exe` should successfully launch RStudio.

- If you get compilation errors related to `R_running_as_main_program`, you're working with a version of R that is missing an `extern` declaration on this symbol (this is known to be an issue in R-3.2). Find where R is installed on your system, and add `extern` to the declaration of `R_running_as_main_program` in `Rinterface.h` (see https://github.com/wch/r-source/commit/a20404b9b8310ef5e58f50458a492400abbea4bf).

- RStudio uses git during the build + install phases with `cmake`. On Windows, you can use the the Git installer provided [here](https://git-scm.com/download/win) -- after installing to the default location, you can put `C:\Program Files\Git\cmd` on the `PATH` (_not_ `C:\Program Files\Git\bin`)