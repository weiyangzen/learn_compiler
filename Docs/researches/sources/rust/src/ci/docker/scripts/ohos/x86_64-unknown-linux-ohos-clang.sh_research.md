# Research: sources/rust/src/ci/docker/scripts/ohos/x86_64-unknown-linux-ohos-clang.sh

## Purpose
This wrapper invokes the OHOS SDK C compiler for the Rust `x86_64-unknown-linux-ohos` target.

## Important APIs/Data Structures
It calls OHOS `clang` with `-target x86_64-linux-ohos`, `--sysroot=/opt/ohos-sdk/native/sysroot`, and `-D__MUSL__`.

## Control Flow
The wrapper uses `exec` to replace itself with clang and appends all caller arguments.

## Dependencies
It depends on the fixed OHOS SDK path installed by `ohos-sdk.sh`.

## Integration Points
It can be selected by Rust bootstrap or Cargo as the C compiler for x86_64 OHOS native code.

## Risks
Absolute paths and fixed target flags make the script sensitive to SDK layout and target specification changes.

## Test/Build Signals
Signals are successful C compilation for x86_64 OHOS and later Rust target build success.
