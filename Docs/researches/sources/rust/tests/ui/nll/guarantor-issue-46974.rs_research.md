# Research: sources/rust/tests/ui/nll/guarantor-issue-46974.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that NLL analysis propagates lifetimes correctly through field accesses, Box accesses, etc.

## Important APIs/Data Structures
3 `fn` item(s): `foo`, `bar`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L7: `//~ ERROR cannot assign to `*s``; L12: `//~ ERROR lifetime may not live long enough`.
