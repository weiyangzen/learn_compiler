# Research: sources/rust/library/std/src/sys/random/redox.rs

## Purpose
Provides random bytes on Redox by reading from the random scheme.

## Important APIs and Data Structures
Exports `fill_bytes`; uses a global `OnceLock<File>` named `SCHEME`.

## Control Flow
Initializes `/scheme/rand` on first use, then reads exactly the requested bytes. Any open or read failure panics.

## Dependencies
Uses `crate::fs::File`, `Read`, and `OnceLock`.

## Integration Points
Selected by `random/mod.rs` for `target_os = "redox"`.

## Risks
The cached file must remain valid across calls. Failures are fatal through `expect`.

## Test and Build Signals
No local tests; Redox runtime tests validate behavior.
