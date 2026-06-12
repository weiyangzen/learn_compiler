# Research: sources/rust/tests/ui/consts/const-eval/issue-84957-const-str-as-bytes.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `issue 84957 const str as bytes`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful build/codegen.

## Important APIs/Data Structures
- `trait Foo` is declared in `trait Foo {}`.
- `struct Bar` is declared in `struct Bar {`.
- `fn example` is declared in `fn example(_: &Box<dyn Foo>) {}`.
- `const BARS` is declared in `const BARS: &[Bar] = &[`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `todo!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-pass`.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
