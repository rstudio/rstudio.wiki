**WORK IN PROGRESS...**

# M1 Mac Dev Machine Setup

How to go from a clean M1 Mac to an RStudio IDE development machine.

## Preliminaries

- (terminal): `/usr/sbin/softwareupdate --install-rosetta --agree-to-license`
- Install XCode from the Mac App Store (Qt SDK won't install without this)
- Launch XCode once and accept license
- (terminal): `xcode-select --install`
- Install preferred browser if not using Safari
- Install Qt 5.12.8 via the open-source online installer at https://qt.io
    - When you reach the "Select Components" screen, you won't see version 5.12.8 until you check "LTS" and click Refresh
    - Select the MacOS and QtWebEngine components

## Summary of Differences from Intel Machine Setup

- Homebrew package manager (https://brew.sh/) must be installed twice; once for M1, once for Intel
- M1 native JDK11 is not currently available via Homebrew; must install manually (details below)
    - You _can_ use an Intel JDK11, but GWT builds will take longer
