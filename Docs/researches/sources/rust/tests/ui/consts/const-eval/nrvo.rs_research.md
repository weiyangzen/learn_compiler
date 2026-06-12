# Research: sources/rust/tests/ui/consts/const-eval/nrvo.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `nrvo`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `fn init` is declared in `const fn init(buf: &mut [u8; 1024]) {`.
- `fn nrvo` is declared in `const fn nrvo() -> [u8; 1024] {`.
- `const BUF` is declared in `const BUF: [u8; 1024] = nrvo();`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 1 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[inline(never)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
