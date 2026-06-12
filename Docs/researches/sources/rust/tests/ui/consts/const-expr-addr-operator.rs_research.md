# Research: sources/rust/tests/ui/consts/const-expr-addr-operator.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const expr addr operator`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `fn main` is declared in `pub fn main() {`.
- `const X` is declared in `const X: &'static u32 = &22;`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- match expressions test pattern, discriminant, or value selection behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass (FIXME(62277): could be check-pass?)`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
