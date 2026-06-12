# Research: sources/rust/library/std/src/sys/args/common.rs

## Purpose
Defines the shared owned command-line argument iterator used by many platform-specific args backends.

## Important APIs/Data Structures
`Args` wraps `vec::IntoIter<OsString>` and is explicitly `!Send` and `!Sync`. It provides `Args::new`, `Debug`, `Iterator`, `DoubleEndedIterator`, and `ExactSizeIterator`, including optimized methods such as `next_chunk`, `advance_by`, `try_fold`, and `len`.

## Control Flow
Platform modules collect arguments into `Vec<OsString>` and call `Args::new`. Iteration then delegates directly to the inner vector iterator while preserving ownership of each `OsString` item.

## Dependencies
Depends on `OsString`, `Vec`, iterator traits, `NonZero`, `Try`, and array iteration support.

## Integration Points
Re-exported by platform args modules for Unix-like, Windows, Motor, UEFI, WASI, WALI, Xous, and related targets.

## Risks
The iterator is intentionally non-sendable even though it owns data. Any platform backend must ensure strings are already fully owned and valid before constructing it.

## Test/Build Signals
Iterator trait behavior is inherited from `Vec::IntoIter`. Tests should validate size hints, double-ended iteration, and debug output through representative platform modules.
