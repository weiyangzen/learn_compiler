# Research: sources/rust/tests/ui/nll/issue-27282-move-match-input-into-guard.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Issue 27282: Example 2: This sidesteps the AST checks disallowing mutable borrows in match guards by hiding the mutable borrow in a guard behind a move (of the mutably borrowed match input) within a closure. This example is not rejected by AST borrowck (and then reliably It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, closures/coroutines, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, closures, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L13: `//~^ ERROR use of moved value: `b` [E0382]`; L23: `//~^ ERROR use of moved value: `b` [E0382]`.
