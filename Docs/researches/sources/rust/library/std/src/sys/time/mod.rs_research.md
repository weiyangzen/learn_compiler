# Research: sources/rust/library/std/src/sys/time/mod.rs

## Purpose
This file selects the platform implementation for std's system time primitives and re-exports the chosen `Instant`, `SystemTime`, and `UNIX_EPOCH`.

## Important APIs/Data Structures
The key construct is a `cfg_select!` block mapping targets to modules: Hermit, Motor, SGX, SOLID, UEFI, Unix/WASI/TeeOS, Vexos, Windows, Xous, or unsupported. It exposes only `pub use imp::{Instant, SystemTime, UNIX_EPOCH}`.

## Control Flow
Compilation chooses exactly one backend module or imported external implementation. For Vexos it composes `Instant` from `vexos` and `SystemTime`/`UNIX_EPOCH` from `unsupported`.

## Dependencies
It depends on sibling backend files and external target modules such as `moto_rt::time` where applicable.

## Integration Points
Higher-level `std::time` code consumes the uniform backend API. Thread sleep and parking paths also use `Duration` and `Instant` semantics supplied by this selection indirectly through PAL functions.

## Risks
The cfg ordering must remain mutually exclusive and complete. A target routed to `unsupported` will panic on `now()` for time operations. Mixed Vexos behavior intentionally supports monotonic time but not wall-clock time.

## Test/Build Signals
Cross-target std builds are the primary signal. Platform time tests should verify that the selected backend supports expected `Instant` and `SystemTime` operations.
