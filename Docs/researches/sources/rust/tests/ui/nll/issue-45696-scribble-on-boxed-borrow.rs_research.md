# Research: sources/rust/tests/ui/nll/issue-45696-scribble-on-boxed-borrow.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: rust-lang/rust#45696: This test is checking that we *cannot* return mutable borrows that would be scribbled over by destructors before the return occurs. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `Scribble`; 1 `impl` block(s); 7 `fn` item(s): `borrowed_scribble`, `boxed_borrowed_scribble`, `boxed_boxed_borrowed_scribble`, `scribbled`, `boxed_scribbled`, `boxed_boxed_scribbled`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, generic parameters.

## Control Flow
The test exercises loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius`. Inline compiletest diagnostics include 3 error. Representative markers: L34: `//~ ERROR borrow may still be in use when destructor runs [E0713]`; L39: `//~ ERROR borrow may still be in use when destructor runs [E0713]`; L44: `//~ ERROR borrow may still be in use when destructor runs [E0713]`.
