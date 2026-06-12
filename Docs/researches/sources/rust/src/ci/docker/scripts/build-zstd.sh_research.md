# Research: sources/rust/src/ci/docker/scripts/build-zstd.sh

## Purpose
This script builds zstd from source and makes its libraries available under the Rust CI custom root.

## Important APIs/Data Structures
`ZSTD=1.5.6` pins the upstream release. A local `hide_output` function logs long build commands to `/tmp/zstd_build.log`.

## Control Flow
It downloads the release tarball from GitHub, extracts it, builds with `CFLAGS=-fPIC`, runs `make install`, copies installed `libzstd*` artifacts from `/usr/local/lib` into `/rustroot/lib64`, and removes sources.

## Dependencies
It depends on curl, tar, Make, compiler toolchain, `/usr/local` install behavior, and `/rustroot/lib64`.

## Integration Points
The copied libraries are found through Rust CI library paths during builds that need zstd compression or linking support.

## Risks
The script assumes `make install` always writes to `/usr/local/lib`. A changed zstd install layout or missing `/rustroot/lib64` can break the copy step.

## Test/Build Signals
Successful `make`, `make install`, and presence of `/rustroot/lib64/libzstd*` are direct signals; downstream artifact compression and linking are integration signals.
