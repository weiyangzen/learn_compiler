# Research: sources/rust/tests/ui/nll/issue-27282-mutate-before-diverging-arm-3.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This is testing an attempt to corrupt the discriminant of the match arm in a guard, followed by an attempt to continue matching on that corrupted discriminant in the remaining match arms. Basically this is testing that our new NLL feature of emitting a fake read on each match arm is catching cases like this. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `struct` item(s): `ForceFnOnce`; 1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, closures/coroutines, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, loops, closures, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`. Inline compiletest diagnostics include 1 error. Representative markers: L22: `//~^ ERROR cannot mutably borrow `x` in match guard [E0510]`.
