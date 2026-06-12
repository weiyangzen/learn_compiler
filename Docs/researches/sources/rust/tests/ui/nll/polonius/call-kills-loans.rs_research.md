# Research: sources/rust/tests/ui/nll/polonius/call-kills-loans.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: `Call` terminators can write to a local which has existing loans and those need to be killed like a regular assignment to a local. This is a simplified version of issue 47680, is correctly accepted by NLL but was incorrectly rejected by Polonius because of these missing `killed` facts. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `struct` item(s): `Thing`; 1 `impl` block(s); 2 `fn` item(s): `next`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: polonius_next polonius`; `@ check-pass`; `@ [polonius_next] compile-flags: -Z polonius=next`; `@ [polonius] compile-flags: -Z polonius`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
