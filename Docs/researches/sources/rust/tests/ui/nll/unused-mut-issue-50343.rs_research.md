# Research: sources/rust/tests/ui/nll/unused-mut-issue-50343.rs

## Purpose
NLL borrow-checker UI regression test focused on `unused-mut-issue-50343`.

## Important APIs/Data Structures
1 `fn` item(s): `main`. lint attributes: `deny(unused_mut)`, `allow(unused_variables)`. Key language surfaces: closures/coroutines.

## Control Flow
The test exercises loops, closures, method or function calls.

## Dependencies
Explicit dependencies include `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
Compiletest directives: `@ run-rustfix`. Inline compiletest diagnostics include 1 error. Representative markers: L8: `//~^ ERROR: variable does not need to be mutable`.
