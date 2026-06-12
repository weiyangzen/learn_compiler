# Research: sources/rust/tests/ui/not-panic/not-panic-safe-5.rs

## Purpose
panic-safety trait UI test focused on `not-panic-safe-5`.

## Important APIs/Data Structures
2 `fn` item(s): `assert`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: raw pointers/casts, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::panic::UnwindSafe`, `std::cell::UnsafeCell`, standard library paths.

## Integration Points
Integrated with UI tests for `std::panic` marker traits and diagnostic stability.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L9: `//~ ERROR E0277`. Runtime or const-result assertions are present and should remain semantically equivalent.
