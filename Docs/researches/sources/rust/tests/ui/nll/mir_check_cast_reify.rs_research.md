# Research: sources/rust/tests/ui/nll/mir_check_cast_reify.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Test that we relate the type of the fn type to the type of the fn ptr when doing a `ReifyFnPointer` cast. This test is a bit tortured, let me explain: The `where 'a: 'a` clause here ensures that `'a` is early bound, which is needed below to ensure that this test hits the path we are It stresses outlives, implied-bound, and well-formedness reasoning.

## Important APIs/Data Structures
3 `fn` item(s): `foo`, `bar`, `main`. lint attributes: `allow(dead_code)`. Key language surfaces: lifetimes, associated types/constants, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, method or function calls, moves/assignments, borrows/reborrows, generic or HRTB bounds, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics.

## Risks
Diagnostic text, span placement, and error ordering are brittle because inline `//~ ERROR` annotations encode expected compiler output.

## Test/Build Signals
No leading `//@` directives; expected behavior is inferred from inline diagnostics or default UI compilation. Inline compiletest diagnostics include 1 error. Representative markers: L36: `//~^ ERROR lifetime may not live long enough`.
