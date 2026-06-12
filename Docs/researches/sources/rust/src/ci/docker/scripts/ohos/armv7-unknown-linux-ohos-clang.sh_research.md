# Research: sources/rust/src/ci/docker/scripts/ohos/armv7-unknown-linux-ohos-clang.sh

## Purpose
This wrapper invokes the OHOS SDK C compiler for the Rust `armv7-unknown-linux-ohos` target.

## Important APIs/Data Structures
It uses `clang`, target `arm-linux-ohos`, the OHOS sysroot, `-D__MUSL__`, and ARMv7 codegen flags for architecture, float ABI, tuning, and Thumb mode.

## Control Flow
The wrapper replaces itself with clang via `exec`, injecting fixed target flags before all caller-provided arguments.

## Dependencies
It depends on `/opt/ohos-sdk/native/llvm/bin/clang` and `/opt/ohos-sdk/native/sysroot`.

## Integration Points
Cargo build scripts and Rust bootstrap can use it as `CC_armv7_unknown_linux_ohos`.

## Risks
Incorrect ABI flags can produce binaries incompatible with the Rust target or SDK libraries. Absolute paths make SDK relocation unsupported.

## Test/Build Signals
Signals are successful compilation of C dependencies and OHOS armv7 Rust target builds.
