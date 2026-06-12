# Research: sources/rust/tests/ui/nll/polonius/nll-problem-case-2-issue-92038.rs

## Purpose
Polonius/NLL borrow-checker UI regression test. Source comments identify this as: This test demonstrates a shortcoming of NLL known as problem case #2 https://rust-lang.github.io/rfcs/2094-nll.html#problem-case-2-conditional-control-flow This MCVE is copied from https://github.com/rust-lang/rust/issues/92038. It compares or targets Polonius-sensitive loan analysis where requested by directives.

## Important APIs/Data Structures
1 `fn` item(s): `reborrow`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references.

## Control Flow
The test exercises `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest as a Polonius/NLL comparison or targeted Polonius regression. Revision directives make the same source participate in multiple compile modes. Custom compile flags are part of the expected behavior. The compile-only success path is intentional.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Polonius and legacy borrow checking may intentionally diverge, so revisions and flags must stay aligned.

## Test/Build Signals
Compiletest directives: `@ ignore-compare-mode-polonius (explicit revisions)`; `@ revisions: nll polonius legacy`; `@ [polonius] check-pass`; `@ [polonius] compile-flags: -Z polonius=next`; `@ [legacy] check-pass`; `@ [legacy] compile-flags: -Z polonius=legacy`. Inline compiletest diagnostics include 1 error. Representative markers: L16: `//[nll]~ ERROR: cannot borrow `*a` as mutable more than once at a time`.
