# Research: sources/rust/src/ci/docker/scripts/ohos-openssl.sh

## Purpose
This script installs the OHOS OpenSSL support source package into `/opt/ohos-openssl`.

## Important APIs/Data Structures
The pinned input is the `ohos-rs/ohos-openssl` tag `0.1.0` tarball URL. The install directory is `/opt/ohos-openssl`.

## Control Flow
It creates the install directory, downloads the tarball, and extracts it with one leading path component stripped.

## Dependencies
It depends on curl, tar, GitHub availability, and write access to `/opt`.

## Integration Points
OHOS Rust CI builders can reference `/opt/ohos-openssl` when compiling crates or tools that need OpenSSL for OpenHarmony.

## Risks
There is no checksum verification. The tag contents must remain compatible with the pinned OHOS SDK and target compiler wrappers.

## Test/Build Signals
Signals are successful extraction and downstream OHOS builds finding OpenSSL headers/libraries or build scripts.
