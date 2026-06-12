# Research: sources/rust/src/ci/docker/scripts/ohos/x86_64-unknown-linux-ohos-clang++.sh

## Purpose
This wrapper invokes the OHOS SDK C++ compiler for the Rust `x86_64-unknown-linux-ohos` target.

## Important APIs/Data Structures
It calls OHOS `clang++` with `-target x86_64-linux-ohos`, fixed sysroot, and `-D__MUSL__`.

## Control Flow
The script simply `exec`s the compiler with the target/sysroot flags and forwards every argument.

## Dependencies
It depends on the OHOS native SDK installation in `/opt/ohos-sdk`.

## Integration Points
It serves as the C++ compiler for x86_64 OHOS target builds in Docker CI.

## Risks
The wrapper lacks checks for SDK presence or compiler version. Target spelling must stay aligned with the OHOS SDK.

## Test/Build Signals
Signals are successful x86_64 OHOS C++ compilation and downstream Rust build completion.
