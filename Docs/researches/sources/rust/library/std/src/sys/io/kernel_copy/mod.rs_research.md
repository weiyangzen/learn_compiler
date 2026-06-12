# Research: sources/rust/library/std/src/sys/io/kernel_copy/mod.rs

## Purpose
This module selects whether `io::copy` can use platform kernel-copy specialization.

## Important APIs/Data Structures
It defines `CopyState` with `Ended(u64)` and `Fallback(u64)`, and exports `kernel_copy`.

## Control Flow
For Linux and Android, it compiles `linux.rs` and re-exports its `kernel_copy`. For all other targets, `kernel_copy` immediately returns `CopyState::Fallback(0)`.

## Dependencies
The specialized branch depends on `linux.rs`; the fallback branch only depends on `Read`, `Write`, and `Result`.

## Integration Points
`sys/io/mod.rs` re-exports `CopyState` and `kernel_copy`. Higher-level `io::copy` uses `Ended` to finish without a generic loop or `Fallback(n)` to continue after any bytes already copied.

## Risks
The fallback byte count is part of the contract; returning the wrong count would corrupt `io::copy` totals. Target cfgs must match platforms where Linux syscalls are actually available.

## Test/Build Signals
Linux tests validate the specialized branch. Cross-target builds validate fallback compilation.
