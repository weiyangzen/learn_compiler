# Research: sources/rust/tests/ui/consts/const-eval/ice-packed.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ice packed`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `struct Num` is declared in `pub struct Num(u64);`.
- `impl` block exercises trait/type behavior through `impl Num {`.
- `const ZERO` is declared in `pub const ZERO: Self = Num(0);`.
- `fn decrement` is declared in `pub fn decrement(a: Num) -> Num {`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- match expressions test pattern, discriminant, or value selection behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`; `#[derive(Copy, Clone, PartialEq, Eq)]`; `#[repr(packed)]`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
