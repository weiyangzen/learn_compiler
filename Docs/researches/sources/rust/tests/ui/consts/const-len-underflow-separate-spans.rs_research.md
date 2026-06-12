# Research: sources/rust/tests/ui/consts/const-len-underflow-separate-spans.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const len underflow separate spans`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const ONE` is declared in `const ONE: usize = 1;`.
- `const TWO` is declared in `const TWO: usize = 2;`.
- `const LEN` is declared in `const LEN: usize = ONE - TWO;`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `unimplemented!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Revision-specific directives mean compiletest runs the file under multiple configurations.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ revisions: old next`; `//@[next] compile-flags: -Znext-solver`; `//~^ NOTE failed here`; `//~| ERROR attempt to compute `1_usize - 2_usize`, which would overflow`; `//~^ NOTE constant`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
