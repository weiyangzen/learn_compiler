# Research: sources/rust/tests/ui/consts/const-extern-fn/const-extern-fn-requires-unsafe.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const extern fn requires unsafe`. It is scoped to `sources/rust/tests/ui/consts/const-extern-fn` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `const unsafe` is declared in `const unsafe extern "C" fn foo() -> usize {`.
- `const unsafe` is declared in `const unsafe extern "C-unwind" fn bar() -> usize {`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR call to unsafe function `foo` is unsafe and requires unsafe function or block`; `//~^ ERROR call to unsafe function `bar` is unsafe and requires unsafe function or block`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
