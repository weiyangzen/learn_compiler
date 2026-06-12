# Research: sources/rust/tests/ui/nll/issue-27282-reborrow-ref-mut-in-guard.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Issue 27282: This is a variation on issue-27282-move-ref-mut-into-guard.rs It reborrows instead of moving the `ref mut` pattern borrow. This means that our conservative check for mutation in guards will reject it. But I want to make sure that we continue to reject it (under NLL) even when that conservative check goes away. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, closures/coroutines, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, loops, closures, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`. Inline compiletest diagnostics include 2 error. Representative markers: L14: `//~^ ERROR cannot borrow `r` as mutable, as it is immutable for the pattern guard`; L24: `//~^ ERROR cannot borrow `r` as mutable, as it is immutable for the pattern guard`.
