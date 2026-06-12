# Research: sources/rust/tests/ui/nll/issue-54556-temps-in-tail-diagnostic.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: D("other").next(&_thing1).end()

## Important APIs/Data Structures
1 `struct` item(s): `D`; 2 `impl` block(s); 4 `fn` item(s): `main`, `drop`, `next`, `end`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L5: `//~ ERROR does not live long enough`.
