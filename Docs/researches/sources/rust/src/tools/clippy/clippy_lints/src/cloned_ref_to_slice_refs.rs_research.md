# Research: sources/rust/src/tools/clippy/clippy_lints/src/cloned_ref_to_slice_refs.rs

## Purpose
This file implements `CLONED_REF_TO_SLICE_REFS`, replacing single-element slice references built from cloned references with `slice::from_ref`.

## Important APIs/data structures
`ClonedRefToSliceRefs` stores an MSRV reference. `is_needless_clone_or_equivalent` detects `Clone` or clone-like methods and computes deref/borrow adjustments needed to use the original reference directly, including `OsString`/`OsStr` and `PathBuf`/`Path` special cases.

## Control flow
`check_expr` requires MSRV support for `slice::from_ref` or const `slice::from_ref`, a shared borrow of a one-element array, a clone-like method call as the sole element, immutable or const-evaluable receiver, and access to `std` or `core`. It then suggests `std/core::slice::from_ref(adjusted_receiver)`.

## Dependencies
It depends on Clippy config/MSRV, clone-like method detection from `crate::methods`, mutability and const-evaluability checks, rustc adjustment data, lang item `Clone`, symbols, and diagnostics.

## Integration points
This is a standalone late expression lint. It integrates with standard-library detection through `std_or_core` and with method classification through Clippy's shared clone-like utility.

## Risks
Clone implementations can have side effects, which the lint documents as a known problem. The mutability and const-evaluability checks reduce risk, and special adjustment logic is needed to avoid wrong reference levels.

## Test/build signals
Tests should cover `clone`, clone-like methods, mutable receivers, const contexts, `PathBuf` and `OsString` adjustments, unavailable MSRV, and no-std/core suggestions.
