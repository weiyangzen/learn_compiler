# Research: sources/rust/src/ci/docker/scripts/crosstool-ng.sh

## Purpose
This script builds and installs crosstool-NG 1.28.0 into `/usr/local`.

## Important APIs/Data Structures
`CT_NG=1.28.0` pins the release. The script patches `packages/zlib/package.desc` to use `zlib.net/fossils`.

## Control Flow
It downloads the crosstool-NG release tarball, extracts it, applies the zlib download-location workaround, runs `./bootstrap`, configures with `/usr/local` prefix, builds, installs, and removes the source tree.

## Dependencies
It depends on curl, tar, autotools, Make, and root installation permission.

## Integration Points
`crosstool-ng-build.sh` consumes the installed `ct-ng` command to build specific cross toolchains from defconfig files.

## Risks
The zlib sed replacement is coupled to upstream package metadata. Any crosstool-NG build system change can require new prerequisites or break bootstrap.

## Test/Build Signals
Success is `ct-ng` being installed and able to run `olddefconfig` and `build` in later scripts.
