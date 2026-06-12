# Research: sources/rust/src/tools/clippy/tests/ui/match_wildcard_for_single_variants.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `match_wildcard_for_single_variants` lint through focused positive and negative UI cases for match wildcard for single variants behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/match_wildcard_for_single_variants.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 165 lines and 10 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `match_wildcard_for_single_variants`, `manual_non_exhaustive`.
- Crate attributes/directives: `warn(clippy::match_wildcard_for_single_variants); allow(dead_code); allow(clippy::manual_non_exhaustive)`.
- Local definitions: enum `Foo`, enum `Color`, enum `Bar`, enum `Enum`, fn `f`, fn `main`, fn `test`.
- Notable APIs and syntax under test: `match`.

## Control Flow
- Execution is organized around fn `f`, fn `main`, fn `test`.
- Local types (enum `Foo`, enum `Color`, enum `Bar`, enum `Enum`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `10` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: self::Color as C.

## Integration Points
- Integrated as a Clippy UI fixture for `match_wildcard_for_single_variants`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/match_wildcard_for_single_variants.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `match_wildcard_for_single_variants` diagnostics at 10 annotated location(s).
