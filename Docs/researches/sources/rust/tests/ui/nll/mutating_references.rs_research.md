# Research: sources/rust/tests/ui/nll/mutating_references.rs

## Purpose
NLL borrow-checker UI regression test focused on `mutating_references`.

## Important APIs/Data Structures
1 `struct` item(s): `List`; 2 `fn` item(s): `to_refs`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: mutable references, generic parameters.

## Control Flow
The test exercises `if`/conditional branches, loops, early `return` paths, method or function calls, moves/assignments, borrows/reborrows.

## Dependencies
Explicit dependencies include `Box` allocation/ownership, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The executable path is expected to run successfully.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ run-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior. Runtime or const-result assertions are present and should remain semantically equivalent.
