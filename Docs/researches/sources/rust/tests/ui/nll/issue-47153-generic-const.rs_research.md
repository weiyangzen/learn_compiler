# Research: sources/rust/tests/ui/nll/issue-47153-generic-const.rs

## Purpose
NLL borrow-checker UI regression test. Source comments identify this as: Regression test for #47153: constants in a generic context (such as a trait) used to ICE.

## Important APIs/Data Structures
1 `trait` item(s): `Foo`; 1 `struct` item(s): `Bar`; 1 `impl` block(s); 2 `const` item(s): `B`, `B`; 1 `fn` item(s): `main`. lint attributes: `allow(warnings)`. Key language surfaces: associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, const/static evaluation.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
