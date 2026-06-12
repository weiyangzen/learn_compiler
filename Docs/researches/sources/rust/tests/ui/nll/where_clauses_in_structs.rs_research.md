# Research: sources/rust/tests/ui/nll/where_clauses_in_structs.rs

## Purpose
NLL borrow-checker UI regression test focused on `where_clauses_in_structs`.

## Important APIs/Data Structures
1 `struct` item(s): `Foo`; 2 `fn` item(s): `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L12: `//~^ ERROR lifetime may not live long enough`.
