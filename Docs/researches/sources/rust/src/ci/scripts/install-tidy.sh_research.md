# Research: sources/rust/src/ci/scripts/install-tidy.sh

## Purpose
This script installs HTML Tidy on macOS ARM CI runners when needed.

## Important APIs/Data Structures
It uses `isMacOS` and `uname -m`, installing `tidy-html5` only for `arm64`.

## Control Flow
On macOS x86_64 it does nothing. On macOS arm64 it runs `brew install tidy-html5`. Unknown macOS architectures fail.

## Dependencies
It depends on `shared.sh`, Homebrew, and macOS runner architecture.

## Integration Points
Rust tidy and documentation checks may require the `tidy` executable on macOS builders.

## Risks
Assumes x86_64 macOS has Tidy preinstalled. Homebrew package availability can change.

## Test/Build Signals
Signals are successful Homebrew installation and tidy/doc checks finding the executable.
