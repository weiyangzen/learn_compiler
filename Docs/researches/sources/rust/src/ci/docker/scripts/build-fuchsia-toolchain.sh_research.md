# Research: sources/rust/src/ci/docker/scripts/build-fuchsia-toolchain.sh

## Purpose
This script installs the Fuchsia SDK, Zircon libraries, and a matching Clang toolchain into a Linux CI image.

## Important APIs/Data Structures
Pinned inputs include `FUCHSIA_SDK_ID`, `FUCHSIA_SDK_SHA256`, `CLANG_DOWNLOAD_ID`, and `CLANG_DOWNLOAD_SHA256`. Functions `install_clang` and `install_zircon_libs` separate compiler and SDK installation.

## Control Flow
Each installer downloads a CIPD archive, checks SHA-256, unzips it, copies files into `/usr/local` or `/usr/local/core-linux-amd64-fuchsia-sdk`, and removes temporary directories. Clang symlinks are created for `x86_64-unknown-fuchsia-*` and `aarch64-unknown-fuchsia-*`.

## Dependencies
It depends on curl, unzip, sha256sum, `/usr/local` write access, and the Docker `hide_output` helper.

## Integration Points
The installed SDK and toolchain are consumed by Fuchsia Rust targets and by `fuchsia-test-runner.py`, which expects SDK tools such as `ffx`, `cmc`, and runtime libraries.

## Risks
CIPD IDs and hashes must stay in sync. Copying the Clang tree into `/usr/local` can affect other distributions in the same image.

## Test/Build Signals
Successful SHA checks, unzip, symlink creation, and later Fuchsia target builds are the main signals.
