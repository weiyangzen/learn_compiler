# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/trait_aliases.rs

## Purpose

This file provides focused coverage for trait alias inference. Its single test verifies that a trait alias carrying an associated type equality constraint exposes that projection to generic code using the alias as a bound.

## Important APIs and Data Structures

- `check_types` is the only imported test helper.
- The fixture enables `#![feature(trait_alias)]`.
- `trait A` declares associated type `Output`.
- `trait B = A<Output = u32>` aliases `A` while binding `Output`.
- `pub fn a<T: B>(x: T::Output)` is the use site; the inline marker asserts that `x` has type `u32`.

## Control Flow

The `projection` test passes a fixture to `check_types`. The harness parses the trait alias, lowers the bound `T: B`, expands or elaborates the alias into its underlying trait predicate, applies the associated type equality, and checks the marked expression. A passing test means `T::Output` normalizes through the alias-bound projection to `u32`.

## Dependencies

This test depends on the `hir-ty` test harness and on trait alias support in lowering and trait solving. It also depends on associated type projection normalization, generic parameter environment construction, and inline type-marker checking.

## Integration Points

- Connects parser/lowering support for `trait B = ...` with the type inference harness.
- Validates that alias bounds contribute projection constraints to the parameter environment.
- Complements the larger trait test suite by isolating trait-alias projection behavior in a minimal fixture.

## Risks

- Trait aliases are feature-gated and relatively narrow in this file, so the test does not cover aliases with multiple traits, lifetimes, where clauses, auto traits, or nested aliases.
- A solver change that keeps `T::Output` as an unresolved projection would fail the marker, but broader trait alias elaboration regressions may need additional fixtures.
- Because the test uses `check_types`, it only checks the marked expression and not a full inference snapshot or diagnostics.

## Test/Build Signals

The direct signal is the `projection` unit test passing. Build success confirms the trait alias syntax fixture remains accepted by the parser/test harness. Behavioral success is the inline marker resolving `x` to exactly `u32`.
