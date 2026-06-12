# Research: sources/rust/src/ci/docker/scripts/ohos/aarch64-unknown-linux-ohos-clang++.sh

## Purpose
This wrapper invokes the OHOS SDK C++ compiler for the Rust `aarch64-unknown-linux-ohos` target.

## Important APIs/Data Structures
It calls `/opt/ohos-sdk/native/llvm/bin/clang++` with `-target aarch64-linux-ohos`, the OHOS sysroot, and `-D__MUSL__`.

## Control Flow
The script immediately `exec`s clang++ with fixed target/sysroot flags followed by all caller arguments.

## Dependencies
It depends on `ohos-sdk.sh` having installed the SDK and sysroot under `/opt/ohos-sdk`.

## Integration Points
Rust build configuration can use this wrapper as the C++ compiler for aarch64 OHOS native dependencies.

## Risks
Any SDK path or target triple change requires updating the wrapper. Fixed `__MUSL__` may be wrong if OHOS libc assumptions change.

## Test/Build Signals
Signals are successful C++ compilation/linking for aarch64 OHOS crates or native build scripts.
