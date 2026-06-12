# Research: sources/rust/src/tools/clippy/tests/ui/missing_trait_methods.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_trait_methods` lint through focused positive and negative UI cases for missing trait methods behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_trait_methods.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 72 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_trait_methods`, `needless_lifetimes`.
- Crate attributes/directives: `allow(unused, clippy::needless_lifetimes); warn(clippy::missing_trait_methods)`.
- Local definitions: struct `Partial`, struct `Complete`, trait `A`, trait `B`, trait `MissingMultiple`, fn `provided`, fn `required`, fn `a`, fn `b`, fn `one`, fn `two`, fn `three`, fn `main`, fn `eq`.
- Notable APIs and syntax under test: `todo!`.

## Control Flow
- Execution is organized around fn `provided`, fn `required`, fn `a`, fn `b`, fn `one`, fn `two`, fn `three`, fn `main`, fn `eq`.
- Local types (struct `Partial`, struct `Complete`, trait `A`, trait `B`, trait `MissingMultiple`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_trait_methods`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_trait_methods.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `missing_trait_methods` diagnostics at 6 annotated location(s).
