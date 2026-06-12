# Research: sources/rust/src/ci/docker/scripts/make3.sh

## Purpose
This script installs GNU Make 3.81 into `/usr`, likely for compatibility testing or older build-environment parity.

## Important APIs/Data Structures
The only pinned input is the upstream `make-3.81.tar.gz` archive URL. Installation prefix is `/usr`.

## Control Flow
It downloads and extracts Make 3.81, runs `./configure --prefix=/usr`, builds, installs, then removes the extracted source directory.

## Dependencies
It depends on curl, tar, a C compiler, Make or a compatible bootstrap make, and root permission to install under `/usr`.

## Integration Points
Dockerfiles can use this before Rust bootstrap to ensure a particular Make version is available in `PATH`.

## Risks
Make 3.81 is very old and may require patches on newer systems. Installing to `/usr` can replace the distribution's default `make`.

## Test/Build Signals
Success is `make install` completing and subsequent build scripts invoking the expected GNU Make.
