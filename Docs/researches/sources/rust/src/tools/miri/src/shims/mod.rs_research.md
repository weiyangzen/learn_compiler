# Research: sources/rust/src/tools/miri/src/shims/mod.rs

## Purpose
This module is the root of Miri's shim subsystem. It declares private and public shim submodules, re-exports shared descriptor and native-lib hooks, and defines the common result contract for shim emulation.

## Important APIs/Data Structures
The module exposes `native_lib` only for Unix builds with the `native-lib` feature. It re-exports `FdId`, `FdTable`, `FileDescription`, `FileDescriptionRef`, and `WeakFileDescriptionRef` from `files`. It also re-exports Unix epoll/dir table types and native-lib trace initialization hooks when available. `EmulateItemResult` encodes post-dispatch behavior: return, unwind, already jumped, or unsupported.

## Control Flow
There is no runtime control flow beyond module wiring. The enum is consumed by foreign-item dispatchers to decide whether to jump to a return block, begin unwinding, do nothing because a callee already scheduled control transfer, or continue fallback lookup.

## Dependencies
The module depends on all shim submodules compiling consistently: architecture intrinsics, allocation, backtrace, files, math, Unix, Windows, environment, extern statics, panic, signature checking, time, TLS, and unwind.

## Integration Points
Every shim implementation reaches this root through `crate::shims`. The `EmulateItemResult` enum is the shared protocol between top-level foreign dispatch and specialized subdispatchers.

## Risks
Visibility choices here define the public surface among Miri modules. Feature-gated re-exports must match feature-gated module declarations or downstream code will fail to compile on non-native-lib or non-Unix builds.

## Test/Build Signals
Primary signals are cross-target builds, especially Unix, Windows, and builds without `native-lib`. Compile failures in submodule visibility or enum variant handling surface quickly through foreign item and platform shim tests.
