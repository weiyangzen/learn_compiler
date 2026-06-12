# Research: sources/rust/tests/ui/nll/issue-54382-use-span-of-tail-of-block.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-54382-use-span-of-tail-of-block`.

## Important APIs/Data Structures
1 `struct` item(s): `D`; 2 `impl` block(s); 5 `fn` item(s): `main`, `drop`, `next`, `end`, `side_effects`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L8: `//~^ ERROR does not live long enough`.
