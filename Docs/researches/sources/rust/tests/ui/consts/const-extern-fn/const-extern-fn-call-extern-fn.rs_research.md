# Research: sources/rust/tests/ui/consts/const-extern-fn/const-extern-fn-call-extern-fn.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const extern fn call extern fn`. It is scoped to `sources/rust/tests/ui/consts/const-extern-fn` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn regular_in_block` is declared in `fn regular_in_block();`.
- `const extern` is declared in `const extern "C" fn bar() {`.
- `const extern` is declared in `const extern "C" fn foo() {`.
- `fn main` is declared in `fn main() {}`.

## Control Flow
- contains `fn main` as the compiletest entry point.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- contains an `extern` block for foreign item linkage.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//~^ ERROR: cannot call non-const function`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
