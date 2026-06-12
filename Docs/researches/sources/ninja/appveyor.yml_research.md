# Research: sources/ninja/appveyor.yml

## Purpose

`appveyor.yml` defines legacy AppVeyor CI coverage for Ninja on Windows/MSYS2 MinGW and Ubuntu Linux. It bootstraps Ninja through `configure.py` and runs a small test set.

## Important APIs and Data Structures

- The build version is `1.0.{build}`.
- Images are `Visual Studio 2017` and `Ubuntu2204`.
- Environment matrix values are `MSYSTEM: MINGW64` and `MSYSTEM: LINUX`.
- Matrix exclusions pair MinGW only with Visual Studio and Linux only with Ubuntu.
- `test: off` means all checks run in build scripts.

## Control Flow

For MinGW, AppVeyor runs MSYS2 bash, installs `re2c`, bootstraps with `--platform mingw`, builds `all`, and runs `ninja_syntax_test.py`. For Ubuntu, it bootstraps, builds `all`, runs syntax tests, and runs `output_test.py`.

## Dependencies

It depends on AppVeyor images, MSYS2 package repositories, Python, a C++ toolchain, re2c, and shell execution.

## Integration Points

This file provides non-GitHub CI coverage and specifically exercises the Python bootstrap build path for MinGW and Linux.

## Risks

Visual Studio 2017 is old, and AppVeyor images/package mirrors may drift. The test coverage is much narrower than GitHub Actions CMake workflows. `test: off` can make failures appear as build-script failures only.

## Test and Build Signals

Signals include successful bootstrap, `./ninja all`, syntax test success, and Linux output test success. MinGW does not run the output test in this configuration.
