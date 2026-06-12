# Research: sources/rust-clippy/tests/ui/assigning_clones.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `redundant_clone`, `ptr_arg`, `needless_late_init`, `box_collection`, `boxed_local`, and `assigning_clones`.

## Important APIs/Data Structures
functions: `clone`, `clone_from`, `clone_method_rhs_val`, `clone_method_rhs_ref`, `clone_method_lhs_val`, `clone_function_lhs_mut_ref`, `clone_function_lhs_val`, `clone_function_through_trait`, `clone_function_through_type`, and `clone_function_fully_qualified`; structs: `HasCloneFrom`, `HasDeriveClone`, `HasCloneImpl`, `FakeClone`, `AvoidRecursiveCloneFrom`, `HasDeref`, `FakeToOwned`, `NoDrop`, `DerefWrapper`, and `DerefWrapperWithClone`; macro invocations/definitions: `format!`, `macro_rules!`, `clone_inside!`, and `todo!`; crate/item attributes include `allow(unused)`, `allow(clippy::redundant_clone)`, `allow(clippy::ptr_arg)`, `allow(clippy::needless_late_init)`, `allow(clippy::box_collection)`, `allow(clippy::boxed_local)`, `warn(clippy::assigning_clones)`, and `derive(Clone)`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `std::borrow::ToOwned`, `std::ops::{Add, Deref, DerefMut}`, and `std::path::PathBuf`; uses cfg gates `test`.

## Integration Points
compile-test directives are embedded, including `//~^ assigning_clones`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 10789 bytes across 448 lines.
