# Research: sources/rust/tests/ui/nll/issue-21114-ebfull.rs

## Purpose
NLL borrow-checker UI regression test focused on `issue-21114-ebfull`.

## Important APIs/Data Structures
3 `fn` item(s): `i_used_to_be_able_to`, `but_after_nightly_update_now_i_gotta`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: associated types/constants, generic parameters.

## Control Flow
The test exercises early `return` paths, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include `std::collections::HashMap`, `std::sync::Mutex`, standard library paths, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
The main risk is over-simplifying the minimized source and losing the compiler behavior it was preserving.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
