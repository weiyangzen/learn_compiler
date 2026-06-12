# Research: sources/rust/tests/ui/nll/relate_tys/var-appears-twice.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that the NLL `relate_tys` code correctly deduces that a function returning always its first argument can be upcast to one that returns either first or second argument.

## Important APIs/Data Structures
2 `type` item(s): `DoubleCell`, `DoublePair`; 2 `fn` item(s): `make_cell`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L20: `//~ ERROR`.
