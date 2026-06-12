# Research: sources/rust/tests/ui/consts/const-eval/ub-incorrect-vtable.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ub incorrect vtable`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `trait Trait` is declared in `trait Trait {}`.
- `const INVALID_VTABLE_ALIGNMENT` is declared in `const INVALID_VTABLE_ALIGNMENT: &dyn Trait =`.
- `const INVALID_VTABLE_SIZE` is declared in `const INVALID_VTABLE_SIZE: &dyn Trait =`.
- `struct W` is declared in `struct W<T>(T);`.
- `fn drop_me` is declared in `fn drop_me(_: *mut usize) {}`.
- `const INVALID_VTABLE_ALIGNMENT_UB` is declared in `const INVALID_VTABLE_ALIGNMENT_UB: W<&dyn Trait> =`.
- `const INVALID_VTABLE_SIZE_UB` is declared in `const INVALID_VTABLE_SIZE_UB: W<&dyn Trait> =`.
- `const INVALID_VTABLE_UB` is declared in `const INVALID_VTABLE_UB: W<&dyn Trait> =`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 7 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- looping control flow can affect CTFE or const-prop behavior.

## Dependencies
- uses macro invocation `assert!`.
- uses macro invocation `println!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ stderr-per-bitwidth`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(transparent)]`; `#[derive(Copy, Clone)]`; `#[repr(C)]`; `//~^^ ERROR vtable`; `//~^^ ERROR expected a vtable pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
