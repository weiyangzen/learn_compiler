# Research: sources/yasm/.github/workflows/build.yml

## Purpose
This GitHub Actions workflow builds, tests, and packages Yasm on macOS and Ubuntu for pushes and pull requests.

## Important APIs/Data Structures
Important workflow structures are the `build-host` job matrix with `macos-latest` and `ubuntu-latest`, `MACOSX_DEPLOYMENT_TARGET`, and artifact names used by `actions/upload-artifact`.

## Control Flow
Each matrix job checks out code, installs autotools on macOS, runs `./autogen.sh`, `make`, `make check`, `make dist`, and uploads generated `yasm-*.tar.gz` archives.

## Dependencies
Depends on GitHub Actions, `actions/checkout@v3`, `actions/upload-artifact@v3`, Homebrew on macOS, Autotools, Make, and the repository's Autotools build.

## Integration Points
Integrates CI with the Autotools path rather than the CMake path, validating generated distribution archives on two host OS families.

## Risks
Pinned action major versions may need maintenance. Ubuntu relies on runner-provided autotools while macOS installs them explicitly. The workflow does not exercise Windows or CMake builds.

## Test/Build Signals
CI job success, `make check`, `make dist`, and uploaded artifacts are the primary signals.
