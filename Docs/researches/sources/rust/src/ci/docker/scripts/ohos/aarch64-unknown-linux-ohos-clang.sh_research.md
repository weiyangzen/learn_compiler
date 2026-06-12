# Research: sources/rust/src/ci/docker/scripts/ohos/aarch64-unknown-linux-ohos-clang.sh

## Purpose
This wrapper invokes the OHOS SDK C compiler for the Rust `aarch64-unknown-linux-ohos` target.

## Important APIs/Data Structures
It calls `/opt/ohos-sdk/native/llvm/bin/clang` with `-target aarch64-linux-ohos`, `--sysroot=/opt/ohos-sdk/native/sysroot`, and `-D__MUSL__`.

## Control Flow
The script uses `exec` so the wrapper process is replaced by clang while preserving all caller arguments.

## Dependencies
It depends on the OHOS SDK native LLVM toolchain and sysroot installed at fixed `/opt` paths.

## Integration Points
Rust bootstrap or Cargo build scripts can use this as `CC` for aarch64 OHOS builds.

## Risks
The wrapper encodes absolute SDK layout and a fixed target spelling. It has no validation before delegating to clang.

## Test/Build Signals
Signals are successful C compilation for OHOS native dependencies and Rust standard library target builds.
