# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/opaque_types.rs

## Purpose
This file tests opaque type handling in hir-ty, especially associated type position `impl Trait`, nested opaque types, `impl Trait` inside associated type constraints, auto-trait leakage, and a regression involving return-position `impl Copy`. It also contains an ignored TAIT test that documents removed or pending support.

## Important APIs/Data Structures
- `check_types` validates selected rendered/inferred types.
- `check_no_mismatches` validates that accepted opaque-type constructs produce no type mismatch diagnostics.
- `check_infer_with_mismatches` and `check_infer` validate detailed snapshots for TAIT and regression cases.
- Fixtures define traits with associated types, `type Item = impl Foo`, nested wrapper structs, iterator-like constraints, `Send`, `Copy`, and `impl Sized`.
- One test is annotated `#[ignore = "..."]` because TAIT support was removed and needs rework around `#[define_opaque]`.

## Control Flow
The associated-type tests define traits and impls whose associated types are opaque, then call trait methods and assert the displayed result. Tuple and nested-tuple tests call generic functions constrained by associated types containing `impl Value` and assert no mismatch. The ignored TAIT test has both a no-mismatch fixture and a mismatch snapshot, preserving expected behavior for a currently disabled path. The final tests check auto-trait leakage from `impl Sized` to `Send` constraints and a regression where a function returning `impl Copy` constructs a value with an unconstrained generic field.

## Dependencies
- Depends on `expect_test`, `crate::tests::check_infer`, and sibling helpers.
- Relies on opaque type lowering, associated type normalization, trait solving, auto-trait leakage rules, return-position impl trait, and diagnostic handling for opaque mismatches.
- Uses minicore features such as `send` and `copy` in targeted fixtures.

## Integration Points
Opaque types bridge lowering, trait solving, type display, and diagnostics. This module protects editor-visible display of opaque associated types and ensures trait constraints with embedded `impl Trait` remain usable during inference. It also records the boundary between supported associated-position opaque types and currently ignored TAIT behavior.

## Risks
- Opaque identity and reveal rules are easy to conflate, especially for nested associated types and tuple constraints.
- Displayed forms such as `impl Foo + ?Sized` can change if sized-bound defaults or normalization behavior changes.
- Auto-trait leakage must be permissive enough for valid calls but not so broad that it accepts invalid opaque values.
- The ignored TAIT test can drift from current implementation if it is not revisited when TAIT support changes.

## Test/Build Signals
The file contains 7 `#[test]` cases, with one ignored TAIT test. Passing active tests signals that associated opaque types, selected embedded `impl Trait` constraints, auto-trait leakage, and the recorded regression behave as expected.
