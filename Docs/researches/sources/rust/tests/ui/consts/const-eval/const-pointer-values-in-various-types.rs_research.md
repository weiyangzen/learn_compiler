# Research: sources/rust/tests/ui/consts/const-eval/const-pointer-values-in-various-types.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const pointer values in various types`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `union Nonsense` is declared in `union Nonsense {`.
- `fn main` is declared in `fn main() {`.
- `const I32_REF_USIZE_UNION` is declared in `const I32_REF_USIZE_UNION: usize = unsafe { Nonsense { int_32_ref: &3 }.u };`.
- `const I32_REF_U8_UNION` is declared in `const I32_REF_U8_UNION: u8 = unsafe { Nonsense { int_32_ref: &3 }.uint_8 };`.
- `const I32_REF_U16_UNION` is declared in `const I32_REF_U16_UNION: u16 = unsafe { Nonsense { int_32_ref: &3 }.uint_16 };`.
- `const I32_REF_U32_UNION` is declared in `const I32_REF_U32_UNION: u32 = unsafe { Nonsense { int_32_ref: &3 }.uint_32 };`.
- `const I32_REF_U64_UNION` is declared in `const I32_REF_U64_UNION: u64 = unsafe { Nonsense { int_32_ref: &3 }.uint_64 };`.
- `const I32_REF_U128_UNION` is declared in `const I32_REF_U128_UNION: u128 = unsafe { Nonsense { int_32_ref: &3 }.uint_128 };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 29 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ only-x86_64`; `//@ stderr-per-bitwidth`; `//@ dont-require-annotations: NOTE`; `//@ ignore-parallel-frontend different alloc ids`; `#[repr(C)]`; `//~^ ERROR unable to turn pointer into integer`; `//~^ ERROR uninitialized`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
