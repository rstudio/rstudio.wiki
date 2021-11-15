**WORK IN PROGRESS...**

# M1 Mac Dev Machine Setup

How to go from a clean M1 Mac to an RStudio IDE development machine.

## Preliminaries

- (terminal): `/usr/sbin/softwareupdate --install-rosetta --agree-to-license`
- Install XCode from the Mac App Store (Qt SDK won't install without this)
- Launch XCode once and accept license, wait for it to install components
- (terminal): `xcode-select --install`
- Install Qt 5.12.8 via "Download the Qt Online Installer" near bottom of https://www.qt.io/download-open-source
    - Use the default installation folder (~/Qt)
    - Select "Custom installation"
    - On "Select Components" screen, select Archive then click Filter button, otherwise you won't see version 5.12.8
    - Find Qt 5.12.8, expand it, and select the `macOS` and `Qt WebEngine` components

## Summary of Differences from Intel Machine Setup

- Homebrew package manager (https://brew.sh/) must be installed twice; once for M1, once for Intel
- M1 native JDK11 is not currently available via Homebrew; must install manually (details below)
    - You _can_ use an Intel JDK11, but GWT builds will take longer
