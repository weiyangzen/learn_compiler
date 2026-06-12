# Research: sources/rust/tests/ui/not-panic/not-panic-safe.rs

## Purpose
panic-safety trait UI test focused on `not-panic-safe`.

## Important APIs/Data Structures
2 `fn` item(s): `assert`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::panic::UnwindSafe`, standard library paths.

## Integration Points
Integrated with UI tests for `std::panic` marker traits and diagnostic stability.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L9: `//~^ ERROR the type `&mut &mut &i32` may not be safely transferred across an unwind bounda`. Runtime or const-result assertions are present and should remain semantically equivalent.
