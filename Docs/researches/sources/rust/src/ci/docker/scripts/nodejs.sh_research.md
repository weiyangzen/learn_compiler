# Research: sources/rust/src/ci/docker/scripts/nodejs.sh

## Purpose
This script installs a pinned Node.js and Yarn into a CI image.

## Important APIs/Data Structures
`NODEJS_VERSION=v20.12.2`, `YARN_VERSION=1.22.22`, and `INSTALL_PATH=${1:-/node}` define the installed toolchain.

## Control Flow
It downloads the Linux x64 Node.js tarball, extracts it, moves it to the install path, and invokes the bundled `npm` through the installed `node` binary to globally install Yarn.

## Dependencies
It depends on curl, tar with xz support, network access, and an x86_64 Linux environment.

## Integration Points
Rust CI tool and docs jobs can use this Node/Yarn installation for JavaScript-based tooling.

## Risks
The script is hard-coded to `linux-x64`; it will not work for ARM Linux without changes. No checksum verification is performed here.

## Test/Build Signals
Signals are the presence of `${INSTALL_PATH}/bin/node`, npm success installing Yarn, and downstream commands resolving Node/Yarn.
