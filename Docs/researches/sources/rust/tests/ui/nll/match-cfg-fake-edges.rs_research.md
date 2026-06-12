# Research: sources/rust/tests/ui/nll/match-cfg-fake-edges.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that we have enough false edges to avoid exposing the exact matching algorithm in borrow checking. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
5 `fn` item(s): `all_patterns_are_tested`, `guard_always_precedes_arm`, `guard_may_be_skipped`, `guard_may_be_taken`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 11 error, 1 warn. Representative markers: L14: `//~ ERROR use of moved value`; L17: `//~ WARN irrefutable`; L22: `//~ ERROR use of moved value`; L28: `//~ ERROR borrow of moved value`. Additional markers continue through the file.
