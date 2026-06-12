# Research: sources/rust/src/tools/clippy/tests/ui/map_identity.rs
## Purpose
This Rust source is a Clippy UI test that checks identity `map` closures and functions that do not change the value. It is scoped to `sources/rust/src/tools/clippy/tests/ui/map_identity.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 184 lines and 26 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `map_identity`, `needless_return`, `disallowed_names`.
- Crate attributes/directives: `warn(clippy::map_identity); allow(clippy::needless_return, clippy::disallowed_names)`.
- Local definitions: struct `Foo`, struct `Foo2`, struct `Bar`, struct `Bar2`, fn `main`, fn `issue7189`, fn `not_identity`, fn `issue11764`, fn `issue13904`, fn `issue15198`, fn `structs`, fn `tuple_structs`.
- Notable APIs and syntax under test: `take`, `next`, `map`, `collect`, `map_err`, `clone`, `copied`, `match`, `Result`, `Option`, `Iterator`.

## Control Flow
- Execution is organized around fn `main`, fn `issue7189`, fn `not_identity`, fn `issue11764`, fn `issue13904`, fn `issue15198`, fn `structs`, fn `tuple_structs`.
- Local types (struct `Foo`, struct `Foo2`, struct `Bar`, struct `Bar2`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `26` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: foo::{Foo, Foo2}.
- Compiletest directives present in the file: `//@require-annotations-for-level: ERROR`.

## Integration Points
- Integrated as a Clippy UI fixture for `map_identity`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/map_identity.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `map_identity` diagnostics at 26 annotated location(s).
