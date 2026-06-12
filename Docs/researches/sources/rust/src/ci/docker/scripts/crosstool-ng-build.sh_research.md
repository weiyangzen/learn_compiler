# Research: sources/rust/src/ci/docker/scripts/crosstool-ng-build.sh

## Purpose
This script runs crosstool-NG to build a configured cross toolchain inside a Docker image.

## Important APIs/Data Structures
It expects `crosstool.defconfig` in the current directory and uses crosstool-NG commands `ct-ng olddefconfig` and `ct-ng build`. A local `hide_output` captures build logs.

## Control Flow
If run as root, it re-execs as the `rustbuild` user. It creates a `build` directory, copies the defconfig to `.config`, normalizes it with `ct-ng olddefconfig`, runs `ct-ng build`, then removes the build directory.

## Dependencies
It depends on the `rustbuild` user from `rustbuild-setup.sh`, installed `ct-ng`, a valid defconfig, and build prerequisites from apt.

## Integration Points
Dockerfiles use it after installing crosstool-NG to materialize target-specific C toolchains under `/x-tools` or configured prefixes.

## Risks
The root-to-user transition assumes the current script path remains executable. Build failures can be long and opaque except for `/tmp/build.log`.

## Test/Build Signals
Signals are successful `ct-ng build` and generated cross compiler binaries available to subsequent Rust target builds.
