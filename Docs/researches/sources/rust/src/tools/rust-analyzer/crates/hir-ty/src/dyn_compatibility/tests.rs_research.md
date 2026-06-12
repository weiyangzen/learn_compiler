# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/dyn_compatibility/tests.rs

## Purpose

This file is the focused unit-test suite for `dyn_compatibility.rs`. It builds small rust-analyzer fixture crates, discovers trait definitions in those fixtures, runs dyn-compatibility collection, and compares violation kinds against expected sets. The suite documents expected behavior for object-safety edge cases and rustc issue regressions.

## Important APIs/Data Structures

- `DynCompatibilityViolationKind` is a test-only normalized enum that drops item IDs and keeps only the violation category, making assertions stable across fixture-local IDs.
- `check_dyn_compatibility` is the shared harness. It accepts a rust fixture string and a map-like list from trait name to expected violation kinds.
- `TestDB::with_many_files` creates the test database and file IDs from the fixture.
- `TraitSignature::of` provides trait names for matching fixture declarations to expected entries.
- `dyn_compatibility_with_callback` is the system under test, used to collect every emitted `DynCompatibilityViolation` into a `FxHashSet`.

## Control Flow

Each test calls `check_dyn_compatibility` with a fixture and expected trait outcomes. The helper converts expected vectors into sets keyed by trait name. It then creates a `TestDB`, walks each fixture file's module scope, filters declarations to traits, extracts their names, and skips traits not listed in the expected map.

For each expected trait, the helper attaches the database context, invokes `dyn_compatibility_with_callback`, maps each rich violation into a test-level `DynCompatibilityViolationKind`, and inserts it into a set. It asserts the collected set equals the expected set for that trait. After scanning all files, it asserts that every expected trait name was found in the fixture.

The tests cover categories incrementally: item bounds that may mention `Self`, associated constants, associated type bounds that illegally mention `Self`, by-value `self`, generic methods, method input/output `Self`, static methods, trait-level `Self: Sized`, supertrait GAT inheritance, self-referential supertraits, rustc issue regressions, dispatchable receiver handling, and lifetime GAT incompatibility.

## Dependencies

The tests depend on the rust-analyzer fixture system (`test_fixture::WithFixture`), the in-crate `TestDB`, `hir_def` trait signatures and module scopes, `rustc_hash` collections, and `syntax::ToSmolStr` for name conversion. Many fixture snippets use `//- minicore: ...` directives to inject minimal core traits and lang items such as `dispatch_from_dyn`, `future`, `fmt`, `eq`, `send`, `sync`, and `deref`.

## Integration Points

This suite integrates directly with `dyn_compatibility_with_callback`, so it validates the callback path rather than only the first-violation query path. It also validates integration between fixture parsing, name resolution, trait signature lookup, minicore lang item availability, generic predicate lowering, and solver-backed receiver dispatch checks.

## Risks

Because assertions normalize away function, const, type alias, and trait IDs, the tests verify violation categories but not the exact item or supertrait reported. The helper skips unlisted traits, so fixture support traits can exist without assertions; this is useful but can hide accidental extra trait declarations. Hash-set comparison intentionally ignores duplicate reports and ordering, which means it cannot detect repeated callbacks. Some expected behavior contains FIXME comments, so the tests may preserve known deviations from rustc until the implementation changes.

## Test/Build Signals

Passing this file indicates that the dyn-compatibility callback path can run on fixture crates and produce expected violation categories for representative object-safety scenarios. Failures are strong signals of regressions in generic predicate lowering, associated item enumeration, lang item/minicore setup, supertrait elaboration, or solver obligations for `DispatchFromDyn`.
