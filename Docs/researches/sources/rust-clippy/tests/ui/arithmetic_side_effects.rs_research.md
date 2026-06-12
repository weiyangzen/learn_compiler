# Research: sources/rust-clippy/tests/ui/arithmetic_side_effects.rs

## Purpose
Clippy UI fixture for compile-test diagnostics and suggestion stability; directly names Clippy lints such as `assign_op_pattern`, `erasing_op`, `identity_op`, `no_effect`, `op_ref`, and `unnecessary_owned_empty_strings`.

## Important APIs/Data Structures
functions: `neg`, `association_with_structures_should_not_trigger_the_lint`, `foo`, `hard_coded_allowed`, `const_ops_should_not_trigger_the_lint`, `non_overflowing_ops_or_ops_already_handled_by_the_compiler_should_not_trigger_the_lint`, `unknown_ops_or_runtime_ops_that_can_overflow`, `integer_arithmetic`, `issue_10583`, and `issue_10767`; structs: `Custom`, `Nothing`, `Baz`, `One`, `Two`, and `Foo`; enums: `Foo`; traits: `Trait`; macro invocations/definitions: `macro_rules!`, `todo!`, `impl_arith!`, and `impl_assign_arith!`; crate/item attributes include `feature(f128)`, `feature(f16)`, `allow(`, `warn(clippy::arithmetic_side_effects)`, `derive(Clone, Copy)`, `derive(proc_macro_derive::ShadowDerive)`, and `rustfmt::skip`.

## Control Flow
`main` is the primary compile-test entry point; it sequences representative expressions rather than implementing runtime behavior; helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases; macro definitions or expansions create syntax that the lint must inspect after expansion; branching and loop constructs are intentionally shaped to expose the lint edge cases.

## Dependencies
uses `core::num::{NonZero, Saturating, Wrapping}`, `core::time::Duration`, `core::ops::{AddAssign, DivAssign, MulAssign, RemAssign, SubAssign}`, `core::num::{NonZero, NonZeroU8}`, and `core::ops::Add`; extern crates `proc_macro_derive`; requires nightly features declared at crate level.

## Integration Points
compile-test directives are embedded, including `//@aux-build:proc_macro_derive.rs`, and `//~^ arithmetic_side_effects`; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; nightly feature gates or target-specific directives make the fixture sensitive to compiler and platform support; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the regular Clippy UI compile-test harness and expected output files; source size is 18385 bytes across 765 lines.
