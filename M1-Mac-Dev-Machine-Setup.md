**WORK IN PROGRESS...**

# M1 Mac Dev Machine Setup

Steps to go from a clean M1 Mac to an RStudio IDE development machine.

## Overview of Differences from Intel Machine Setup

- Homebrew package manager (https://brew.sh/) must be installed twice; once for M1, once for Intel
- M1 native JDK11 is not currently available via Homebrew; must install manually
    - You _can_ use an Intel JDK11, but GWT builds will take longer

## Preliminaries

- (terminal): `xcode-select --install`
- (terminal): `/usr/sbin/softwareupdate --install-rosetta --agree-to-license`
- Install preferred browser if not using Safari
- 