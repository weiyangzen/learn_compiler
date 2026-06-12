# Research: sources/rust/src/tools/clippy/tests/ui/mut_mut.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mut_mut` lint through focused positive and negative UI cases for mut mut behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mut_mut.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 93 lines and 7 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mut_mut`, `no_effect`, `uninlined_format_args`, `unnecessary_operation`, `needless_pass_by_ref_mut`.
- Crate attributes/directives: `warn(clippy::mut_mut); allow(unused); allow( clippy::no_effect, clippy::uninlined_format_args, clippy::unnecessary_operation, clippy::needless_pass_by_ref_mut )`.
- Local definitions: struct `Foo`, fn `fun`, fn `less_fun`, fn `main`, fn `issue939`, fn `issue6922`, fn `foo`, fn `bar`, fn `allow_works`, macro `mut_ptr`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `fun`, fn `less_fun`, fn `main`, fn `issue939`, fn `issue6922`, fn `foo`, fn `bar`, fn `allow_works`.
- Local types (struct `Foo`, macro `mut_ptr`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `7` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macros, proc_macros::{external, inline_macros}, std::fmt::Display.
- depends on compiletest auxiliary crates: //@aux-build:proc_macros.rs.
- Compiletest directives present in the file: `//@aux-build:proc_macros.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `mut_mut`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mut_mut.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `mut_mut` diagnostics at 7 annotated location(s).
