# Research: sources/rust/src/tools/clippy/tests/ui/needless_borrow_pat.rs
## Purpose
This Rust source is a Clippy UI test that checks redundant reference layers where autoderef/autoref or coercion already supplies the required type. It is scoped to `sources/rust/src/tools/clippy/tests/ui/needless_borrow_pat.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 168 lines and 12 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `needless_borrow`, `needless_borrowed_reference`, `explicit_auto_deref`.
- Crate attributes/directives: `warn(clippy::needless_borrow); allow(clippy::needless_borrowed_reference, clippy::explicit_auto_deref)`.
- Local definitions: struct `S`, enum `E`, enum `Foo`, trait `T1`, fn `f1`, fn `main`, fn `f2`, fn `f`, macro `m1`, macro `m3`, macro `if_chain`.
- Notable APIs and syntax under test: `String::new`, `clone`, `match`, `if let`.

## Control Flow
- Execution is organized around fn `f1`, fn `main`, fn `f2`, fn `f`.
- Local types (struct `S`, enum `E`, enum `Foo`, trait `T1`, macro `m1`, macro `m3`, macro `if_chain`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `12` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `needless_borrow`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/needless_borrow_pat.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `needless_borrow` diagnostics at 12 annotated location(s).
