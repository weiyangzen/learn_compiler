# Research: sources/rust/tests/ui/nll/outlives-suggestion-simple.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test the simplest of outlives suggestions. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
5 `struct` item(s): `Foo`, `Bar`, `Baz`, `Bar2`, `Foo2`; 5 `impl` block(s); 10 `fn` item(s): `foo1`, `foo2`, `foo3`, `foo4`, `foo`, `get`, `get`, `new`, `get_bar`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, borrows/reborrows, generic or HRTB bounds, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 9 error. Representative markers: L4: `//~ERROR lifetime may not live long enough`; L8: `//~ERROR lifetime may not live long enough`; L12: `//~ERROR lifetime may not live long enough`; L13: `//~^ERROR lifetime may not live long enough`. Additional markers continue through the file.
