# Research: sources/rust/tests/ui/nll/issue-52663-span-decl-captured-variable.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-52663-span-decl-captured-variable`. It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
2 `fn` item(s): `expect_fn`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: closures/coroutines, generic parameters.

## Control Flow
The test exercises closures, method or function calls, moves/assignments, drop/destructor interaction, generic or HRTB bounds.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output. Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ edition:2015..2021`. Inline compiletest diagnostics include 1 error. Representative markers: L10: `//~^ ERROR cannot move out of `x.0`, as `x` is a captured variable in an `Fn` closure [E05`.
