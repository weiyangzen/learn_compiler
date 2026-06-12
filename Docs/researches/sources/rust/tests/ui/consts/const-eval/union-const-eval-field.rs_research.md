# Research: sources/rust/tests/ui/consts/const-eval/union-const-eval-field.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `union const eval field`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `type Field1` is declared in `type Field1 = i32;`.
- `type Field2` is declared in `type Field2 = f32;`.
- `type Field3` is declared in `type Field3 = i64;`.
- `union DummyUnion` is declared in `union DummyUnion {`.
- `const FLOAT1_AS_I32` is declared in `const FLOAT1_AS_I32: i32 = 1065353216;`.
- `const UNION` is declared in `const UNION: DummyUnion = DummyUnion { field1: FLOAT1_AS_I32 };`.
- `fn read_field1` is declared in `const fn read_field1() -> Field1 {`.
- `const FIELD1` is declared in `const FIELD1: Field1 = unsafe { UNION.field1 };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- contains `const fn` definitions used by compile-time evaluation.
- defines 5 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- uses macro invocation `assert_eq!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ dont-require-annotations: NOTE`; `//@ normalize-stderr: "(the raw bytes of the constant) \(size: [0-9]*, align: [0-9]*\)" -> "$1 (size: $$SIZE, align: $$ALIGN)"`; `//@ normalize-stderr: "([[:xdigit:]]{2}\s){4}(__\s){4}\s+│\s+([?|\.]){4}\W{4}" -> "HEX_DUMP"`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`; `//~^ ERROR uninitialized`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
