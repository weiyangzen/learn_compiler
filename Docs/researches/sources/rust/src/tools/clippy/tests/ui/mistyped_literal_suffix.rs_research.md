# Research: sources/rust/src/tools/clippy/tests/ui/mistyped_literal_suffix.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `excessive_precision` lint through focused positive and negative UI cases for excessive precision behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mistyped_literal_suffix.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 72 lines and 16 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `excessive_precision`, `inconsistent_digit_grouping`, `unusual_byte_groupings`.
- Crate attributes/directives: `allow( dead_code, unused_variables, overflowing_literals, clippy::excessive_precision, clippy::inconsistent_digit_grouping, clippy::unusual_byte_groupings )`.
- Local definitions: fn `main`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `16` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macros, proc_macros::with_span.
- depends on compiletest auxiliary crates: //@aux-build: proc_macros.rs.
- Compiletest directives present in the file: `//@aux-build: proc_macros.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `excessive_precision`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mistyped_literal_suffix.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `excessive_precision` diagnostics at 16 annotated location(s).
