# Research: sources/rust/src/tools/clippy/tests/ui/needless_arbitrary_self_type_unfixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `needless_arbitrary_self_type` lint through focused positive and negative UI cases for needless arbitrary self type behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/needless_arbitrary_self_type_unfixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 48 lines and 1 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `needless_arbitrary_self_type`.
- Crate attributes/directives: `warn(clippy::needless_arbitrary_self_type)`.
- Local definitions: struct `S1`, struct `S2`, trait `T1`, trait `T2`, fn `test`, fn `call_with_mut_self`, fn `main`, macro `test_from_expansion`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `test`, fn `call_with_mut_self`, fn `main`.
- Local types (struct `S1`, struct `S2`, trait `T1`, trait `T2`, macro `test_from_expansion`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `1` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macro_attr.
- depends on compiletest auxiliary crates: //@aux-build:proc_macro_attr.rs.
- Compiletest directives present in the file: `//@aux-build:proc_macro_attr.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `needless_arbitrary_self_type`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- The fixture deliberately avoids automatic rustfix for some cases; diagnostics must remain correct without promising unsafe rewrites.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/needless_arbitrary_self_type_unfixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- `no-rustfix`/unfixable status means diagnostics are checked without applying machine fixes.
- The primary build signal is the Clippy UI comparison for `needless_arbitrary_self_type` diagnostics at 1 annotated location(s).
