# Research: sources/rust/tests/ui/nll/issue-54556-used-vs-unused-tails.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: This test case is exploring the space of how blocks with tail expressions and statements can be composed, trying to keep each case on one line so that we can compare them via a vertical scan with the human eye. Each comment on the right side of the line is summarizing the

## Important APIs/Data Structures
1 `struct` item(s): `D`; 2 `impl` block(s); 8 `fn` item(s): `main`, `f_param_ref`, `f_local_ref`, `f`, `drop`, `next`, `end`, `unit`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction, trait object/projection forms, const/static evaluation.

## Dependencies
Explicit dependencies include standard library paths, `Box` allocation/ownership.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 9 error. Representative markers: L11: `//~^ ERROR does not live long enough`; L14: `//~^ ERROR does not live long enough`; L17: `//~^ ERROR does not live long enough`; L20: `//~^ ERROR does not live long enough`. Additional markers continue through the file.
