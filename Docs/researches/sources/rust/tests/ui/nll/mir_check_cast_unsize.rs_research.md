# Research: sources/rust/tests/ui/nll/mir_check_cast_unsize.rs

## Purpose
NLL borrow-checker UI regression test focused on `mir_check_cast_unsize`.

## Important APIs/Data Structures
2 `fn` item(s): `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::fmt::Debug`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L7: `//~^ ERROR lifetime may not live long enough`.
