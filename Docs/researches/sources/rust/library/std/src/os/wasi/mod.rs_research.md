# Research: sources/rust/library/std/src/os/wasi/mod.rs

## Purpose
This is the WASI root module for platform-specific `std` extensions.

## Important APIs/Data Structures
It exports `ffi`, `fs`, and `io`; it exports `net` only for `target_os = "wasi"` with `target_env = "p1"`. The `prelude` re-exports OS string traits, filesystem extension traits, and fd I/O safety traits/types.

## Control Flow
There is no runtime behavior. Conditional attributes mark p1 as stable and p2 as unstable, and cfg gates decide whether networking is present.

## Dependencies
It depends on sibling modules and on the target environment cfg values `p1` and `p2`.

## Integration Points
Users import `std::os::wasi::prelude::*` for descriptor and filesystem extensions. The module is the public entry point for WASI-specific APIs.

## Risks
Preview 1 and Preview 2 have different support levels; exposing the wrong items under p2 would create API or build mismatches. Prelude additions are compatibility-sensitive.

## Test/Build Signals
WASI p1 and p2 builds should verify cfg behavior. Rustdoc should show the module under `target_os = "wasi"` and hide p1-only networking for p2.
