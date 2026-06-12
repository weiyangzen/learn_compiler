# Research: sources/rust/tests/ui/nll/match-guards-always-borrow.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Here is arielb1's basic example from rust-lang/rust#27282 that AST borrowck is flummoxed by: It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
4 `fn` item(s): `should_reject_destructive_mutate_in_guard`, `allow_mutate_in_arm_body`, `allow_move_into_arm_body`, `main`. lint attributes: `allow(unused_mut)`. Key language surfaces: lifetimes, mutable references, closures/coroutines, pattern destructuring.

## Control Flow
The test exercises `match` expressions, `if`/conditional branches, closures, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 2 error. Representative markers: L11: `//~^ ERROR cannot move out of `foo` in pattern guard [E0507]`; L20: `//~^ ERROR cannot move out of `foo` in pattern guard [E0507]`.
