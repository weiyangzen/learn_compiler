# Research: sources/rust/tests/ui/nll/issue-52663-trait-object.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-52663-trait-object`.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `impl` block(s); 2 `fn` item(s): `get`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L15: `//~^^^ ERROR `tmp0` does not live long enough`.
