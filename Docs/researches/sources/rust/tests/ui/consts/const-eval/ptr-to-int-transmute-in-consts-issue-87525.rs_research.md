# Research: sources/rust/tests/ui/consts/const-eval/ptr-to-int-transmute-in-consts-issue-87525.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ptr to int transmute in consts issue 87525`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn foo` is declared in `const fn foo(ptr: *const u8) -> usize {`.
- `trait Human` is declared in `trait Human {`.
- `const ID` is declared in `const ID: usize = {`.
- `fn id_plus_one` is declared in `fn id_plus_one() -> usize {`.
- `struct Type` is declared in `struct Type<T>(T);`.
- `impl` block exercises trait/type behavior through `impl<T> Type<T> {`.
- `fn control` is declared in `fn control(ptr: *const u8) -> usize {`.
- `struct ControlStruct` is declared in `struct ControlStruct;`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 2 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `#![deny(ptr_to_integer_transmute_in_consts)]`; `//~^ ERROR pointers cannot be transmuted to integers`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
