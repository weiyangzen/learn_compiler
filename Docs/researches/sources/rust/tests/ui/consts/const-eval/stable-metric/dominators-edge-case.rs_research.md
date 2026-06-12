# Research: sources/rust/tests/ui/consts/const-eval/stable-metric/dominators-edge-case.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `dominators edge case`. It is scoped to `sources/rust/tests/ui/consts/const-eval/stable-metric` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const DUMMY` is declared in `const DUMMY: Expr = Expr::Path(ExprPath {`.
- `enum Expr` is declared in `pub enum Expr {`.
- `struct ExprPath` is declared in `pub struct ExprPath {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- defines 1 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#![crate_type="lib"]`.
