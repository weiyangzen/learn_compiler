# Research: sources/rust/tests/ui/consts/const-eval/ptr_fragments_mixed.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `ptr fragments mixed`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `static A` is declared in `static A: u8 = 123;`.
- `static B` is declared in `static B: u8 = 123;`.
- `const HALF_PTR` is declared in `const HALF_PTR: usize = std::mem::size_of::<*const ()>() / 2;`.
- `const APTR` is declared in `const APTR: *const u8 = {`.
- `const BPTR` is declared in `const BPTR: *const u8 = {`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
- defines 2 static item(s).
- inline diagnostic annotations bind expected diagnostics to precise source spans.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- Uses only language items and prelude-visible standard library behavior in this source file.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ ignore-parallel-frontend different alloc ids`; `y //~ERROR: unable to read parts of a pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
