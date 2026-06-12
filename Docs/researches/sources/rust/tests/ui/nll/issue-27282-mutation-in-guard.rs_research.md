# Research: sources/rust/tests/ui/nll/issue-27282-mutation-in-guard.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-27282-mutation-in-guard`. It stresses match-arm and guard-specific borrow lifetimes.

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
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L7: `//~^ ERROR cannot move out of `foo` in pattern guard`; L19: `//~^ ERROR cannot move out of `foo` in pattern guard`.
