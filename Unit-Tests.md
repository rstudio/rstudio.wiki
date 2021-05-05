
## Introduction

RStudio has several different varieties of unit tests, corresponding to the different kinds of code in the product; each of them are authored and run differently.

Unit tests are dev-authored and checked into the product repo. They are run by developers on their dev machines, and as part of the official builds.

Failed unit tests do not fail the build; they mark it as "(unstable)".

![screenshot of slack message showing unstable build](images/unstable-build.png)

### Back end

Unit tests for the C++ and R code in the core libraries and session executables are described in [[CPP Unit Tests]]. 

### Front end

Unit tests for the GWT UI are described in [[GWT Unit Tests]].

Dev-authored and checked into product repo with product sources
Location and techniques vary by source language and module
Run on dev boxes by developer:
C++: rstudio-tests (Mac, Linux), rstudio-tests.bat (Windows)
GWT/Java: ant unittest
Running should be considered mandatory on dev boxes
Run via Jenkins during official builds
Failed test during official build marks build as (UNSTABLE) but doesn't fail it

Coverage is very low
New code should strive to include unit tests
Bug fixes should strive to include unit test coverage and/or integration test coverage that would have caught the issue sooner
