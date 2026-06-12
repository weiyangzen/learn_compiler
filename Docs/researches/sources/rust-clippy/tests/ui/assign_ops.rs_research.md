# Research: sources/rust-clippy/tests/ui/assign_ops.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `useless_vec`, and `assign_op_pattern`.

## Important APIs/Data Structures
functions: `main`, `cow_add_assign`, `mul`, `mul_assign`, `non_constant`, `constant`, `add`, `add_assign`, and `do_add`; structs: `Wrap`, and `S`; traits: `Number`, and `NumberConstants`; macro invocations/definitions: `vec!`; crate/item attributes include `allow(clippy::useless_vec)`, `warn(clippy::assign_op_pattern)`, `feature(const_ops)`, `feature(const_trait_impl)`, `derive(Copy, Clone, Debug, PartialEq, Eq)`, and `rustfmt::skip`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `std::num::Wrapping`, `std::ops::{Mul, MulAssign}`, `std::borrow::Cow`, and `std::ops::{Add, AddAssign}`; requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//~^ assign_op_pattern`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 3145 bytes across 139 lines.
