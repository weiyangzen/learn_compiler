# Research: sources/rust/library/core/src/io/error.rs

## Purpose
This file defines the core I/O error taxonomy shared with `std::io`: the raw OS error code type alias and the non-exhaustive `ErrorKind` enum with display strings and primitive conversion support.

## Important APIs/data structures
`RawOsError` is selected by target OS (`usize` on UEFI, `i32` elsewhere). `ErrorKind` lists stable and unstable categories such as `NotFound`, `PermissionDenied`, network errors, filesystem errors, `InvalidInput`, `InvalidData`, `TimedOut`, `WriteZero`, `Unsupported`, `UnexpectedEof`, `OutOfMemory`, `InProgress`, `Other`, and hidden `Uncategorized`. `ErrorKind::as_str` maps each variant to a human-readable static string, and `from_prim` converts discriminants to variants using an exhaustive macro guard.

## Control flow
`as_str` is a direct `match` over all variants. `from_prim` expands to a match on numeric discriminants and includes a compile-time exhaustive match closure so adding or removing variants forces the conversion list to be updated. `fmt::Display` delegates to `as_str`.

## Dependencies
The file depends on `crate::fmt`, `cfg_select!`, stability attributes, and rustc diagnostic attributes. It is re-exported by `core::io::mod`.

## Integration points
`std::io::Error` uses these categories for high-level error inspection and display. OS error mapping code in `std` must map platform-specific error numbers into this non-exhaustive enum while preserving the guidance that applications should use wildcard matches for unknown future categories.

## Risks
Adding variants can break exhaustive downstream matches if users ignore the non-exhaustive guidance, and can also desynchronize `as_str` or `from_prim` if the macro guard is bypassed. `RawOsError` portability matters for new targets; assuming `i32` everywhere would be wrong. `Other` and `Uncategorized` have distinct semantics that tests and mappings must not collapse accidentally.

## Test/build signals
Signals include compile-time exhaustiveness in `from_prim`, display-string tests, target configuration tests for `RawOsError`, rustdoc examples, and `std` platform mapping tests that classify OS errors into expected `ErrorKind` values.
