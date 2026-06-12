# Research: sources/rust/src/tools/clippy/tests/ui/mutex_atomic.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mutex_atomic` lint through focused positive and negative UI cases for mutex atomic behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mutex_atomic.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 80 lines and 15 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mutex_atomic`, `mutex_integer`, `borrow_as_ptr`.
- Crate attributes/directives: `warn(clippy::mutex_integer); warn(clippy::mutex_atomic); allow(clippy::borrow_as_ptr)`.
- Local definitions: fn `main`, fn `issue13378`, fn `wrongly_unmangled_macros`, macro `test_expr`.
- Notable APIs and syntax under test: `Mutex`, `Atomic`.

## Control Flow
- Execution is organized around fn `main`, fn `issue13378`, fn `wrongly_unmangled_macros`.
- Local types (macro `test_expr`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `15` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::sync::Mutex.

## Integration Points
- Integrated as a Clippy UI fixture for `mutex_atomic`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mutex_atomic.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `mutex_atomic` diagnostics at 15 annotated location(s).
