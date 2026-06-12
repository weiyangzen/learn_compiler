# Research: sources/rust/tests/ui/nll/loan_ends_mid_block_pair.rs

## Purpose
NLL borrow-checker UI regression test focused on `loan_ends_mid_block_pair`.

## Important APIs/Data Structures
4 `fn` item(s): `main`, `nll_fail`, `nll_ok`, `capitalize`. feature gates: `rustc_attrs`; lint attributes: `allow(warnings)`. Key language surfaces: lifetimes, mutable references.

## Control Flow
The test exercises method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result. Nightly feature gates make the test sensitive to language feature stabilization or renaming.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L13: `//~^ ERROR [E0506]`.
