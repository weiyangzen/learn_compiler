# Research: sources/rust/src/ci/docker/scripts/sccache.sh

## Purpose
This script installs a pinned sccache binary into Linux Docker images.

## Important APIs/Data Structures
It selects a mirror URL based on `uname -m`, supporting `x86_64` and `aarch64`, and installs to `/usr/local/bin/sccache`.

## Control Flow
The script maps the architecture to a prebuilt musl sccache binary URL, errors on unsupported architectures, downloads it with curl, and marks it executable.

## Dependencies
It depends on curl, Rust CI mirrors, Linux architecture names, and `/usr/local/bin` write permission.

## Integration Points
`src/ci/run.sh` starts an sccache server early in CI. Docker images rely on this script to provide the binary.

## Risks
Unsupported architectures fail immediately. The binary URL is date/version-pinned and must be updated when sccache is bumped.

## Test/Build Signals
Signals are executable `/usr/local/bin/sccache` and successful `sccache --start-server` or stats commands in CI.
