# Research: sources/rust/src/ci/docker/scripts/ohos/armv7-unknown-linux-ohos-clang++.sh

## Purpose
This wrapper invokes the OHOS SDK C++ compiler for the Rust `armv7-unknown-linux-ohos` target.

## Important APIs/Data Structures
It uses `clang++`, target `arm-linux-ohos`, the OHOS sysroot, `-D__MUSL__`, and ARM tuning flags `-march=armv7-a`, `-mfloat-abi=softfp`, `-mtune=generic-armv7-a`, and `-mthumb`.

## Control Flow
The script immediately `exec`s clang++ with its fixed OHOS/ARM flags and appends caller arguments.

## Dependencies
It depends on the native OHOS SDK toolchain and sysroot in `/opt/ohos-sdk`.

## Integration Points
It is the C++ compiler wrapper for native dependencies in armv7 OHOS Rust CI builds.

## Risks
The ARM ABI/tuning flags are policy encoded in the wrapper. Changes to Rust target specification or OHOS SDK expectations must be reflected here.

## Test/Build Signals
Signals are successful armv7 OHOS C++ compilation and link steps in downstream builds.
