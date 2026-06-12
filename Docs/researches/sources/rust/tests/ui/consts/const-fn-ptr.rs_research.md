# Research: sources/rust/tests/ui/consts/const-fn-ptr.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const fn ptr`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn make_fn_ptr` is declared in `const fn make_fn_ptr() -> fn() {`.
- `static STAT` is declared in `static STAT: () = make_fn_ptr()();`.
- `const CONST` is declared in `const CONST: () = make_fn_ptr()();`.
- `fn call_ptr` is declared in `const fn call_ptr() {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- defines 1 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR function pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
