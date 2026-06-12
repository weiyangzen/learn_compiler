# Research: sources/rust/tests/ui/nll/relate_tys/hr-fn-aau-eq-abu.rs

## Purpose
NLL type-relation, HRTB, and universe UI test. Source comments identify this as: Test an interesting corner case that ought to be legal (though the current code actually gets it wrong, see below): a fn that takes two arguments that are references with the same lifetime is in fact equivalent to a fn that takes two references with distinct lifetimes. This is true because the two functions can call one It stresses match-arm and guard-specific borrow lifetimes.

## Important APIs/Data Structures
3 `fn` item(s): `make_cell_aa`, `aa_eq_ab`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::cell::Cell`, standard library paths.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. Custom compile flags are part of the expected behavior.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Match fake edges and guard evaluation order are central; control-flow rewrites can invalidate the regression.

## Test/Build Signals
Compiletest directives: `@ compile-flags:-Zno-leak-check`. Inline compiletest diagnostics include 2 error. Representative markers: L19: `//~^ ERROR mismatched types [E0308]`; L20: `//~| ERROR mismatched types [E0308]`.
