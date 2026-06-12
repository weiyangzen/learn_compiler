# Research: sources/rust/src/tools/clippy/tests/ui/missing_asserts_for_indexing_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_asserts_for_indexing` lint through focused positive and negative UI cases for missing asserts for indexing behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_asserts_for_indexing_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 90 lines and 10 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_asserts_for_indexing`.
- Crate attributes/directives: `allow(unused); warn(clippy::missing_asserts_for_indexing)`.
- Local definitions: struct `Foo`, fn `sum`, fn `subslice`, fn `variables`, fn `index_different_slices`, fn `index_different_slices2`, fn `index_struct_field`, fn `index_struct_different_fields`, fn `shadowing`, fn `issue11856`, fn `assert_after_indexing`, fn `issue14255`, fn `main`.
- Notable APIs and syntax under test: `assert!`.

## Control Flow
- Execution is organized around fn `sum`, fn `subslice`, fn `variables`, fn `index_different_slices`, fn `index_different_slices2`, fn `index_struct_field`, fn `index_struct_different_fields`, fn `shadowing`, fn `issue11856`, fn `assert_after_indexing` and 2 more functions.
- Local types (struct `Foo`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `10` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_asserts_for_indexing`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_asserts_for_indexing_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `missing_asserts_for_indexing` diagnostics at 10 annotated location(s).
