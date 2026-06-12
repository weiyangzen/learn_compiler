# Research: sources/ninja/.github/workflows/windows.yml

## Purpose

`windows.yml` defines Ninja's Windows CI and release binary workflow. It builds Debug and Release configurations for x64 and arm64 using CMake and packages Release executables.

## Important APIs and Data Structures

- Triggers are pull requests, branch pushes, and published releases.
- The `build` job runs on `windows-latest`.
- The matrix includes `arch: x64` and `arch: arm64`, with an artifact suffix for arm64.
- Chocolatey installs `re2c`.
- CMake is configured with `-A ${{ matrix.arch }}` and warnings as errors.

## Control Flow

Each matrix run checks out the repository, installs re2c, configures CMake, builds Debug and Release, tests both configurations except on arm64, zips `build/Release/ninja.exe`, uploads the zip artifact, and publishes it to a release for published release events.

## Dependencies

It depends on Windows GitHub runners, Visual Studio toolchains, Chocolatey, CMake, 7z, checkout, upload-artifact, and release-action.

## Integration Points

This workflow validates Ninja's Windows CMake build and produces Windows release binaries. It also exercises Windows-specific sources through the CMake target graph.

## Risks

ARM64 binaries are built but not tested in this workflow. Chocolatey package availability and runner image updates can break setup. Release artifact names differ only by suffix, so naming consistency matters for consumers.

## Test and Build Signals

Signals include successful Debug and Release builds for both architectures, passing `ninja_test.exe` on x64, zip artifact creation, and release asset upload for published releases.
