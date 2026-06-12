# Research: sources/rust/tests/ui/nll/issue-48623-closure.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-48623-closure`. It stresses move tracking and use-after-move diagnostics.

## Important APIs/Data Structures
1 `struct` item(s): `WithDrop`; 1 `impl` block(s); 3 `fn` item(s): `drop`, `reborrow_from_closure`, `main`. lint attributes: `allow(path_statements)`, `allow(dead_code)`. Key language surfaces: mutable references, closures/coroutines.

## Control Flow
The test exercises loops, closures, method or function calls, moves/assignments, borrows/reborrows, drop/destructor interaction.

## Dependencies
Self-contained Rust source; semantic dependencies are the borrow checker, MIR type checker, and compiletest harness.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
