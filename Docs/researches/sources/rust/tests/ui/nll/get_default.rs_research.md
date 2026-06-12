# Research: sources/rust/tests/ui/nll/get_default.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Basic test for free regions in the NLL code. This test ought to report an error due to a reborrowing constraint. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `Map`; 1 `impl` block(s); 5 `fn` item(s): `get`, `set`, `ok`, `err`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, generic parameters, pattern destructuring.

## Control Flow
The test exercises `match` expressions, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 3 error. Representative markers: L25: `//[nll]~^ ERROR borrowed as immutable`; L36: `//~^ ERROR borrowed as immutable`; L41: `//[nll]~^ ERROR borrowed as immutable`.
