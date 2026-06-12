# Research: sources/rust/tests/ui/not-panic/not-panic-safe-2.rs

## Purpose
panic-safety trait UI test focused on `not-panic-safe-2`.

## Important APIs/Data Structures
2 `fn` item(s): `assert`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::panic::UnwindSafe`, `std::rc::Rc`, `std::cell::RefCell`, standard library paths, `Rc` shared ownership.

## Integration Points
Integrated with UI tests for `std::panic` marker traits and diagnostic stability.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L11: `//~^ ERROR the type `UnsafeCell<i32>` may contain interior mutability and a`; L12: `//~| ERROR the type `UnsafeCell<isize>` may contain interior mutability and a`. Runtime or const-result assertions are present and should remain semantically equivalent.
