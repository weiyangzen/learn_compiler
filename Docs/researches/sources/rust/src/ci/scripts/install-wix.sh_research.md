# Research: sources/rust/src/ci/scripts/install-wix.sh

## Purpose
This script installs the WiX toolset binaries used for Windows installer generation.

## Important APIs/Data Structures
It sets `WIX` to `<checkout>/wix` and downloads `wix311-binaries.zip` from Rust CI mirrors.

## Control Flow
On Windows, it writes `WIX` to the GitHub environment, downloads the zip, creates `wix/bin`, changes into that directory, and extracts the binaries with 7z.

## Dependencies
It depends on Windows/MSYS shell, curl, 7z, shared CI helpers, and Rust CI mirrors.

## Integration Points
Windows distribution jobs use WiX to create combined installers.

## Risks
WiX 3.11 archive layout is assumed. The script does nothing on non-Windows platforms.

## Test/Build Signals
Signals are `WIX` set in the environment and installer build steps locating WiX binaries.
