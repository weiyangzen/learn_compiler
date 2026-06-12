# Research: sources/rust/tests/ui/nll/issue-50461-used-mut-from-moves.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-50461-used-mut-from-moves`. It stresses move tracking and use-after-move diagnostics.

## Important APIs/Data Structures
1 `struct` item(s): `Foo`; 2 `fn` item(s): `use_foo_mut`, `main`. lint attributes: `deny(unused_mut)`, `allow(dead_code)`.

## Control Flow
The test exercises method or function calls, moves/assignments.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
