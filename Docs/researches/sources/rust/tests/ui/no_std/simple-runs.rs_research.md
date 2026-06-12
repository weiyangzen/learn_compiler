# Research: sources/rust/tests/ui/no_std/simple-runs.rs

## Purpose
no_std/no_core compiletest coverage. Source comments identify this as: Check that `no_std` binaries can link and run without depending on `libstd`. It checks compiler behavior when standard runtime assumptions are removed or altered.

## Important APIs/Data Structures
3 `fn` item(s): `panic_handler`, `rust_eh_personality`, `main`. feature gates: `lang_items`. Key language surfaces: lifetimes, raw pointers/casts, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `core::ffi::{c_char, c_int}`, `core::panic::PanicInfo`, `#![no_std]`, extern ABI declarations, core library paths.

## Integration Points
Integrated with UI/link/run tests for no_std, no_core, panic strategy, and platform entry-point behavior. Custom compile flags are part of the expected behavior. The executable path is expected to run successfully.

## Risks
Platform link conventions, panic strategy, and lang item availability affect whether the test is meaningful. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
Compiletest directives: `@ run-pass`; `@ compile-flags: -Cpanic=abort`; `@ ignore-wasm different `main` convention`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior. The test explicitly fixes panic behavior with `-Cpanic=abort`.
