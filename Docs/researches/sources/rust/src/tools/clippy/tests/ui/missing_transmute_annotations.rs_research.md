# Research: sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_transmute_annotations` lint through focused positive and negative UI cases for missing transmute annotations behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 83 lines and 11 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_transmute_annotations`, `let_with_type_underscore`.
- Crate attributes/directives: `warn(clippy::missing_transmute_annotations); allow(clippy::let_with_type_underscore)`.
- Local definitions: enum `Foo`, fn `bar`, fn `foo1`, fn `foo2`, fn `main`, macro `local_bad_transmute`.
- Notable APIs and syntax under test: `transmute`, `unsafe`.

## Control Flow
- Execution is organized around fn `bar`, fn `foo1`, fn `foo2`, fn `main`.
- Local types (enum `Foo`, macro `local_bad_transmute`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `11` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: macro_rules.
- depends on compiletest auxiliary crates: //@aux-build:macro_rules.rs.
- Compiletest directives present in the file: `//@aux-build:macro_rules.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_transmute_annotations`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_transmute_annotations.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Unsafe blocks and transmute examples are intentional; simplification can change the lint boundary being tested.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `missing_transmute_annotations` diagnostics at 11 annotated location(s).
