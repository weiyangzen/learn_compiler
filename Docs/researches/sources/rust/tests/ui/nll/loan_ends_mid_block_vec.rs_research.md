# Research: sources/rust/tests/ui/nll/loan_ends_mid_block_vec.rs

## Purpose
NLL borrow-checker UI regression test focused on `loan_ends_mid_block_vec`.

## Important APIs/Data Structures
4 `fn` item(s): `main`, `nll_fail`, `nll_ok`, `capitalize`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, mutable references.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 3 error. Representative markers: L12: `//~^ ERROR [E0499]`; L14: `//~^ ERROR [E0499]`; L16: `//~^ ERROR [E0499]`.
