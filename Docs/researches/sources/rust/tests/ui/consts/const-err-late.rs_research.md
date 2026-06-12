# Research: sources/rust/tests/ui/consts/const-err-late.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const err late`. It is scoped to `sources/rust/tests/ui/consts` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn black_box` is declared in `fn black_box<T>(_: T) {`.
- `struct S` is declared in `struct S<T>(T);`.
- `impl` block exercises trait/type behavior through `impl<T> S<T> {`.
- `const FOO` is declared in `const FOO: u8 = [5u8][1];`.
- `fn main` is declared in `fn main() {`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.

## Dependencies
- uses macro invocation `unimplemented!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to diagnostic wording and span placement for arithmetic or indexing failures.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ build-fail`; `//@ compile-flags: -C overflow-checks=on`; `//@ dont-require-annotations: NOTE`; `#![allow(arithmetic_overflow, unconditional_panic)]`; `//~^ ERROR index out of bounds: the length is 1 but the index is 1`; `//~| ERROR index out of bounds: the length is 1 but the index is 1`; `black_box((S::<i32>::FOO, S::<u32>::FOO)); //~ NOTE constant`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
