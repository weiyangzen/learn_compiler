# Research: sources/rust/tests/ui/consts/const-extern-fn/const-extern-fn.rs

## Purpose
This Rust UI test covers Rust const semantics behavior for `const extern fn`. It is scoped to `sources/rust/tests/ui/consts/const-extern-fn` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful compilation and execution.

## Important APIs/Data Structures
- `const extern` is declared in `const extern "C" fn foo1(val: u8) -> u8 {`.
- `const extern` is declared in `const extern "C" fn foo2(val: u8) -> u8 {`.
- `const unsafe` is declared in `const unsafe extern "C" fn bar1(val: bool) -> bool {`.
- `const unsafe` is declared in `const unsafe extern "C" fn bar2(val: bool) -> bool {`.
- `const extern` is declared in `const extern "C" fn unsize(x: &[u8; 3]) -> &[u8] {`.
- `const unsafe` is declared in `const unsafe extern "C" fn closure() -> fn() {`.
- `const unsafe` is declared in `const unsafe extern "C" fn use_float() -> f32 {`.
- `fn main` is declared in `fn main() {`.
- Array length expressions and repeat syntax are central to the test data shape.

## Control Flow
- contains `fn main` as the compiletest entry point.
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Main risk is drift between source annotations and rustc diagnostic/output behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ run-pass`; `#[allow(improper_ctypes_definitions)]`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
