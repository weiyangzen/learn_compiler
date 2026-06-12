# Research: sources/rust/library/std/src/sys/pal/hermit/mod.rs

## Purpose
Defines the Hermit platform abstraction layer facade for std runtime startup, unsupported operations, abort, time, futex, and syscall-style error conversion.

## Important APIs/Data Structures
Exports `futex` and Unix-derived `time`. Provides `unsupported`, `unsupported_err`, `abort_internal`, unsafe `init`/`cleanup`, `runtime_entry`, `IsNegative`, `cvt`, and `cvt_r`.

## Control Flow
`runtime_entry` initializes environment, calls the external `main`, runs TLS destructors and thread cleanup, then exits via Hermit ABI. `init` initializes arguments. `cvt` maps negative ABI returns into `io::Error`; `cvt_r` retries interrupted operations.

## Dependencies
Depends on `crate::os::hermit::hermit_abi`, environment and args modules, raw C char types, and std runtime cleanup hooks.

## Integration Points
Selected by `sys/pal/mod.rs` for `target_os = "hermit"`. Its `cvt`/`cvt_r`, futex, time, abort, and unsupported helpers are consumed throughout the Hermit std backend.

## Risks
Startup and cleanup are unsafe single-call contracts and may not run when Rust is embedded externally or aborts. `runtime_entry` assumes a C ABI `main` symbol. `IsNegative::negate` conversions must preserve OS error codes across integer widths.

## Test/Build Signals
Hermit target builds validate exported entry symbols and ABI calls. Runtime smoke tests should check argument/environment initialization, exit code propagation, TLS destructor execution, and interrupted syscall retry behavior.
