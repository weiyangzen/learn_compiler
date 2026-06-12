# Research: sources/rust/tests/ui/nll/user-annotations/issue-57731-ascibed-coupled-types.rs

## Purpose
NLL user-annotation and MIR type-checking UI test. Source comments identify this as: Check that repeated type variables are correctly handled

## Important APIs/Data Structures
3 `type` item(s): `PairUncoupled`, `PairCoupledTypes`, `PairCoupledRegions`; 7 `fn` item(s): `uncoupled_wilds_rhs`, `coupled_wilds_rhs`, `coupled_regions_rhs`, `cast_uncoupled_wilds_rhs`, `cast_coupled_wilds_rhs`, `cast_coupled_regions_rhs`, `main`. feature gates: `type_ascription`; lint attributes: `allow(unused)`. Key language surfaces: lifetimes, associated types/constants, generic parameters, pattern destructuring.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 4 error. Representative markers: L17: `//~ ERROR lifetime may not live long enough`; L22: `//~ ERROR lifetime may not live long enough`; L32: `//~ ERROR lifetime may not live long enough`; L37: `//~ ERROR lifetime may not live long enough`.
