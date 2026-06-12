# Research: sources/rust/library/rustc-std-workspace-std/lib.rs

## Purpose
This shim re-exports the real `std` crate for rustc standard-library workspace consumers.

## Important APIs/Data Structures
The file enables `restricted_std` and does `pub use std::*`. It defines no new public types or functions.

## Control Flow
There is no runtime logic. The crate compiles as a simple forwarding facade.

## Dependencies
It depends on the local `std` crate and the unstable `restricted_std` feature gate.

## Integration Points
Compiler workspace crates can depend on this package while receiving the standard library API surface.

## Risks
The crate must remain transparent. Any added symbols or changed re-export semantics could alter downstream resolution or bootstrap behavior.

## Test/Build Signals
Build success is the only local signal; the manifest disables tests, benches, and docs.
