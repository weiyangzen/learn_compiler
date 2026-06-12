# Research: sources/rust/tests/ui/consts/const-eval/ref_to_int_match.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ref to int match`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {`.
- `union Foo` is declared in `union Foo {`.
- `type Int` is declared in `type Int = u64;`.
- `type Int` is declared in `type Int = u32;`.
- `const BAR` is declared in `const BAR: Int = unsafe { Foo { r: &42 }.f };`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 1 named const item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.
- match expressions test pattern, discriminant, or value selection behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ stderr-per-bitwidth`; `#[repr(C)]`; `#[cfg(target_pointer_width = "64")]`; `#[cfg(target_pointer_width = "32")]`; `//~^ ERROR unable to turn pointer into integer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
