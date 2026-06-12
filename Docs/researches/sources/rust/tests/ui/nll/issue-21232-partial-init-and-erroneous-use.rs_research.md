# Research: sources/rust/tests/ui/nll/issue-21232-partial-init-and-erroneous-use.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test enumerates various cases of interest where an ADT or tuple is partially initialized and then used in some way that is wrong *even* after rust-lang/rust#54987 is implemented. See rust-lang/rust#21232, rust-lang/rust#54986, and rust-lang/rust#54987. See issue-21232-partial-init-and-use.rs for cases of tests that are It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `struct` item(s): `D`, `S`; 1 `impl` block(s); 8 `fn` item(s): `drop`, `cannot_partially_init_adt_with_drop`, `cannot_partially_init_mutable_adt_with_drop`, `cannot_partially_reinit_adt_with_drop`, `cannot_partially_init_inner_adt_via_outer_with_drop`, `cannot_partially_init_inner_adt_via_mutable_outer_with_drop`, `cannot_partially_reinit_inner_adt_via_outer_with_drop`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, generic or HRTB bounds.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 6 error. Representative markers: L28: `//~ ERROR E0381`; L33: `//~ ERROR E0381`; L40: `//~^ ERROR assign of moved value: `d` [E0382]`; L45: `//~ ERROR E0381`. Additional markers continue through the file.
