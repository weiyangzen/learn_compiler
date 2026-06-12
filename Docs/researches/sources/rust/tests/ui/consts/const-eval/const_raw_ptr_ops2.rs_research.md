# Research: sources/rust/tests/ui/consts/const-eval/const_raw_ptr_ops2.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `const raw ptr ops2`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is one or more compiler diagnostics.

## Important APIs/Data Structures
- `fn main` is declared in `fn main() {}`.
- `const Z` is declared in `const Z: i32 = unsafe { *(&1 as *const i32) };`.
- `const Z2` is declared in `const Z2: i32 = unsafe { *(42 as *const i32) }; //~ ERROR dangling pointer`.
- `const Z3` is declared in `const Z3: i32 = unsafe { *(44 as *const i32) }; //~ ERROR dangling pointer`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 3 named const item(s).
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
- Compiletest directives/annotations observed: `const Z2: i32 = unsafe { *(42 as *const i32) }; //~ ERROR dangling pointer`; `const Z3: i32 = unsafe { *(44 as *const i32) }; //~ ERROR dangling pointer`.
- Inline diagnostic annotations are part of the pass/fail signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
