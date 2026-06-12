# Research: sources/rust/tests/ui/consts/const-eval/nonnull_as_ref.rs

## Purpose
This Rust UI test covers compile-time function evaluation (CTFE) behavior for `nonnull as ref`. It is scoped to `sources/rust/tests/ui/consts/const-eval` and records the compiler behavior expected for this focused const-related scenario. The expected outcome is successful type checking.

## Important APIs/Data Structures
- `const NON_NULL` is declared in `const NON_NULL: NonNull<u8> = unsafe { NonNull::new_unchecked((&42u8 as *const u8).cast_mut()) };`.
- `const _` is declared in `const _: () = assert!(42 == *unsafe { NON_NULL.as_ref() });`.
- `fn main` is declared in `fn main() {}`.
- Named const items feed CTFE, const-prop, pattern, or type-level evaluation paths.

## Control Flow
- contains `fn main` as the compiletest entry point.
- defines 2 named const item(s).
- runtime assertions in `main` validate the successfully compiled value path.
- unsafe code drives raw pointer, intrinsic, ABI, or unchecked-operation behavior.

## Dependencies
- `use std::ptr::NonNull;`
- uses macro invocation `assert!`.

## Integration Points
- Integrated through Rust compiletest as a `tests/ui` fixture.
- Expected diagnostics are either inline in this source or in matching compiletest baseline files outside this worker scope.

## Risks
- Sensitive to CTFE validation rules for undefined behavior and unchecked operations.
- Pointer provenance, address stability, and raw pointer formatting rules may change expected behavior.

## Test/Build Signals
- Compiletest directives/annotations observed: `//@ check-pass`.
- Runtime or const-time assertions provide additional behavioral signal.
- Presence of `fn main` makes the file suitable for ordinary UI-test compilation/execution modes.
