# Research: sources/rust/tests/ui/nll/user-annotations/issue-55748-pat-types-constrain-bindings.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: This test is ensuring that type ascriptions on let bindings constrain both: 1. the input expression on the right-hand side (after any potential coercion, and allowing for covariance), *and* 2. the bindings (if any) nested within the pattern on the left-hand

## Important APIs/Data Structures
3 `type` item(s): `PairUncoupled`, `PairCoupledRegions`, `PairCoupledTypes`; 8 `fn` item(s): `uncoupled_lhs`, `swap_regions`, `coupled_regions_lhs`, `swap_types`, `coupled_types_lhs`, `swap_wilds`, `coupled_wilds_lhs`, `main`. lint attributes: `allow(dead_code, unused_mut)`. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 3 error. Representative markers: L33: `//~ ERROR lifetime may not live long enough`; L47: `//~ ERROR lifetime may not live long enough`; L60: `//~ ERROR lifetime may not live long enough`.
