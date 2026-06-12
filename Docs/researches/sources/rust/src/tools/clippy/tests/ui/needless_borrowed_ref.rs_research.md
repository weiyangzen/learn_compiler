# Research: sources/rust/src/tools/clippy/tests/ui/needless_borrowed_ref.rs
## Purpose
This Rust source is a Clippy UI test that checks redundant reference layers where autoderef/autoref or coercion already supplies the required type. It is scoped to `sources/rust/src/tools/clippy/tests/ui/needless_borrowed_ref.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 141 lines and 17 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `needless_borrow`, `needless_borrowed_reference`, `needless_ifs`, `unneeded_wildcard_pattern`.
- Crate attributes/directives: `warn(clippy::needless_borrowed_reference); allow( unused, irrefutable_let_patterns, non_shorthand_field_patterns, clippy::needless_borrow, clippy::needless_ifs, clippy::unneeded_wildcard_pattern )`.
- Local definitions: struct `Struct`, struct `TupleStruct`, enum `Animal`, fn `main`, fn `should_lint`, fn `should_not_lint`, fn `foo`.
- Notable APIs and syntax under test: `match`, `if let`, `is_empty`.

## Control Flow
- Execution is organized around fn `main`, fn `should_lint`, fn `should_not_lint`, fn `foo`.
- Local types (struct `Struct`, struct `TupleStruct`, enum `Animal`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `17` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `needless_borrow`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/needless_borrowed_ref.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `needless_borrow` diagnostics at 17 annotated location(s).
