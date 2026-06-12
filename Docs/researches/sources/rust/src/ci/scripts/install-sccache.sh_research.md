# Research: sources/rust/src/ci/scripts/install-sccache.sh

## Purpose
This script installs sccache on non-Linux CI hosts.

## Important APIs/Data Structures
It downloads pinned sccache v0.10.0 binaries for x86_64 macOS and x86_64 Windows MSVC from Rust CI mirrors.

## Control Flow
On macOS it downloads to `/usr/local/bin/sccache` and chmods it. On Windows it creates a local `sccache` directory, downloads `sccache.exe`, and adds that directory to PATH.

## Dependencies
It depends on curl, chmod on macOS, cygpath and GitHub PATH updates on Windows, and shared platform detection.

## Integration Points
`src/ci/run.sh` starts and queries sccache, so host runners need the binary before build execution.

## Risks
Only x86_64 host binaries are handled. Linux installation is intentionally elsewhere, so host/container boundary assumptions matter.

## Test/Build Signals
Signals are `sccache --start-server` and `sccache --show-adv-stats` succeeding in later CI.
