# Research: sources/rust/tests/ui/nll/maybe-initialized-drop-implicit-fragment-drop.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: FIXME ^ Should not error in the future with implicit dtors, only manually implemented ones

## Important APIs/Data Structures
2 `struct` item(s): `Wrap`, `Foo`; 1 `impl` block(s); 2 `fn` item(s): `drop`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L17: `//~ ERROR cannot assign to `x` because it is borrowed [E0506]`.
