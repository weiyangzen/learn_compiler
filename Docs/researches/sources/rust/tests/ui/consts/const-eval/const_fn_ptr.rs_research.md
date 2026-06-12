# Research: sources/rust/tests/ui/consts/const-eval/const_fn_ptr.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const fn ptr`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn double` is declared in `fn double(x: usize) -> usize { x * 2 }`.
- `fn double_const` is declared in `const fn double_const(x: usize) -> usize { x * 2 }`.
- `const X` is declared in `const X: fn(usize) -> usize = double;`.
- `const X_CONST` is declared in `const X_CONST: fn(usize) -> usize = double_const;`.
- `fn bar` is declared in `const fn bar(x: usize) -> usize {`.
- `fn bar_const` is declared in `const fn bar_const(x: usize) -> usize {`.
- `fn foo` is declared in `const fn foo(x: fn(usize) -> usize, y: usize) -> usize {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 4 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `//@ compile-flags: -Zunleash-the-miri-inside-of-you`; `//~? WARN skipping const checks`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
