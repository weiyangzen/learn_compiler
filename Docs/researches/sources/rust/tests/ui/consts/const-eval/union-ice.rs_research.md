# Research: sources/rust/tests/ui/consts/const-eval/union-ice.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `union ice`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `type Field1` is declared in `type Field1 = i32;`.
- `type Field3` is declared in `type Field3 = i64;`.
- `union DummyUnion` is declared in `union DummyUnion {`.
- `const UNION` is declared in `const UNION: DummyUnion = DummyUnion { field1: 1065353216 };`.
- `const FIELD3` is declared in `const FIELD3: Field3 = unsafe { UNION.field3 };`.
- `const FIELD_PATH` is declared in `const FIELD_PATH: Struct = Struct {`.
- `struct Struct` is declared in `struct Struct {`.
- `const FIELD_PATH2` is declared in `const FIELD_PATH2: Struct2 = Struct2 {`.
- Array length expressions and repeat syntax are central to the test data shape.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 4 named const item(s).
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
- Compiletest directives/annotations observed: `//@ only-x86_64`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`; `//~^ ERROR uninitialized`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
