# Research: sources/rust/tests/ui/consts/const-eval/validate_uninhabited_zsts.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `validate uninhabited zsts`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn foo` is declared in `const fn foo() -> ! {`.
- `enum Void` is declared in `enum Void {}`.
- `struct Empty` is declared in `pub struct Empty(Void);`.
- `const FOO` is declared in `const FOO: [empty::Empty; 3] = [foo(); 3];`.
- `const BAR` is declared in `const BAR: [empty::Empty; 3] = [unsafe { std::mem::transmute(()) }; 3];`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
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
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ dont-require-annotations: NOTE`; `#[derive(Clone, Copy)]`; `unsafe { std::mem::transmute(()) } //~ NOTE inside `foo``; `//~^ ERROR value of the never type`; `//~^ ERROR value of uninhabited type`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
