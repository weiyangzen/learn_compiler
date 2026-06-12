# Research: sources/rust/library/std/src/sys/pal/xous/mod.rs

## Purpose

This file is the Xous platform abstraction entry point. It reuses unsupported common implementations for most OS services, exposes Xous parameter parsing, and provides custom startup/unwind glue for Xous binaries.

## Important APIs/Data Structures

Important modules are `params`, `common`, `eh_unwinding`, and `c_compat`. `EhFrameFinder`, `EH_FRAME_ADDRESS`, and `EH_FRAME_SETTINGS` provide optional unwind frame discovery. `_start` and `abort` are exported C-compatible entry points.

## Control Flow

For non-test builds, `_start` receives an EH frame address and a parameter pointer. If panic unwinding is enabled, it installs a custom unwind frame finder. It records the parameter block through `params::set`, calls the external Rust `main`, and exits through Xous FFI. `abort` exits with status 1.

## Dependencies

The file depends on `unsupported/common.rs`, `unwind` when `panic-unwind` is enabled, `crate::os::xous::ffi::exit`, and the sibling `params` parser.

## Integration Points

The module is selected by std's platform cfg for Xous. Startup passes application parameters to environment and args support through `params`, while most unsupported operations are inherited from the shared unsupported PAL.

## Risks

Startup invariants are strict: `_start` must run before `main`, and the parameter pointer must remain valid. The EH frame finder uses mutable static state and only works when initialized before unwinding is needed.

## Test/Build Signals

Build signals are Xous target builds with and without `panic-unwind`. Runtime signals include successful `_start` handoff, exit status propagation, parameter parsing, and unwind frame lookup for panic-unwind configurations.
