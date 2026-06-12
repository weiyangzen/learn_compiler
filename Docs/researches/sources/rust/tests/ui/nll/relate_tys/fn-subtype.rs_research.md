# Research: sources/rust/tests/ui/nll/relate_tys/fn-subtype.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test that NLL produces correct spans for higher-ranked subtyping errors. It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
1 `fn` item(s): `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, closures/coroutines, generic parameters.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zno-leak-check`. Inline compiletest diagnostics include 1 error. Representative markers: L7: `//~ ERROR mismatched types [E0308]`.
