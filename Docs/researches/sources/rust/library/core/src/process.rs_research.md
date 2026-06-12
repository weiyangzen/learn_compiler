# Research: sources/rust/library/core/src/process.rs

## Purpose

This file defines the minimal process-related API available in `core`: `abort_immediate`. It exists for targets without `std` where a low-overhead immediate process or hardware trap is needed.

## Important APIs and Data Structures

- `abort_immediate() -> !` is unstable under `abort_immediate`, cold, and has a `halt` doc alias.
- On Miri it receives `track_caller` to improve backtraces.
- The function returns the never type and delegates to `crate::intrinsics::abort()`.

## Control Flow

The function has one path: call the abort intrinsic and never return. No destructors run and no IO or C stdio buffers are flushed. The exact machine behavior is target-specific: usually a trap instruction, sometimes an unmangled `abort` call.

## Dependencies

The file depends on `crate::intrinsics::abort` and rustc attributes for instability, cold-path marking, cfg-based Miri caller tracking, and documentation aliases. It links conceptually to `std::process::abort`, but intentionally differs by minimizing overhead and avoiding clean-abort compatibility goals.

## Integration Points

`core::process::abort_immediate` provides a `no_std` termination primitive for compiler/runtime code that wants an immediate trap. It integrates with backend lowering of the abort intrinsic, platform signal/exception behavior, Miri diagnostics, and any higher-level APIs that choose between normal abort and immediate abort.

## Risks

The risk is platform semantics. Consumers must not assume destructor execution, flushing, exit code, signal kind, or C `abort()` behavior. Signal handlers or target backends may change the observed result. Stabilization would require clear cross-platform wording because the API intentionally exposes target-dependent abnormal termination.

## Test and Build Signals

Signals include `core` build success, feature-gate tests, codegen/backend tests for the abort intrinsic, Miri backtrace behavior, and platform tests ensuring the function is divergent. Runtime tests must be isolated because the function terminates the process.
