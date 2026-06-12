# Research: sources/rust-clippy/clippy_lints/src/cloned_ref_to_slice_refs.rs

## Purpose
This file implements `CLONED_REF_TO_SLICE_REFS`, a perf lint that replaces patterns like `&[ref_value.clone()]` with `std::slice::from_ref(ref_value)` when the cloned value is already an immutable reference.

## Important APIs and Data Structures
- `ClonedRefToSliceRefs { msrv }` stores MSRV configuration.
- `check_expr` recognizes immutable borrows of single-element array expressions whose item is a clone-like method call.
- `is_needless_clone_or_equivalent` determines whether the method call is `Clone::clone` or a clone-like conversion and computes any needed borrow/deref prefix.
- Adjustment analysis uses `Adjust`, `DerefAdjustKind`, and `OverloadedDeref` to handle special `OsString` to `OsStr` and `PathBuf` to `Path` cases.

## Control Flow
The lint first checks MSRV, using a stricter const MSRV when inside const context. It then matches `&[item]`, rejects mutable borrows, requires `item` to be a clone-like method call, and ensures the receiver is immutable or const-evaluable. If `std` or `core` is available, it builds a suggestion using `slice::from_ref` and an adjustment prefix returned by `is_needless_clone_or_equivalent`.

## Dependencies
It depends on `clippy_config`, `clippy_utils` diagnostics, MSRV helpers, mutability and const-evaluation helpers, HIR visitors, and `crate::methods::is_clone_like`. Rustc dependencies include HIR expressions, language items, and type adjustments.

## Integration Points
This is a standalone late lint pass. It also reuses method-lint knowledge through `is_clone_like`, making it consistent with other Clippy clone-related diagnostics. The emitted lint uses `CLONED_REF_TO_SLICE_REFS`.

## Risks
The file notes a known limitation: clone implementations may have side effects, and the lint cannot prove purity beyond immutability or const-evaluability. Adjustment reconstruction is delicate for deref-heavy receivers and special path/os string conversions. Incorrect prefixes could produce a type mismatch.

## Test and Build Signals
Tests should include simple reference clones, mutable receivers, const contexts, custom clone-like methods, `PathBuf`/`Path`, `OsString`/`OsStr`, receivers needing deref prefixes, and MSRV boundaries for `slice::from_ref`. Build signals include changes in adjustment APIs or clone-like method detection.
