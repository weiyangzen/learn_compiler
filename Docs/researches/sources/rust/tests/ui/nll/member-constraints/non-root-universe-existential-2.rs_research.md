# Research: sources/rust/tests/ui/nll/member-constraints/non-root-universe-existential-2.rs

## Purpose
NLL member-constraint and universe UI test. Source comments identify this as: Unlike `non-root-universe-existential-1.rs` this previously compiled as it simply didn't define the hidden type of `impl Iterator` when projecting through it. We will do so with the new solver. Further minimizing this is challenging.

## Important APIs/Data Structures
1 `struct` item(s): `Type`; 1 `enum` item(s): `TypeTreeValueIter`; 1 `impl` block(s); 1 `type` item(s): `Item`; 4 `fn` item(s): `next`, `item`, `get_type_tree_values`, `main`. No crate-level feature gates or lint controls are the main surface. Key language surfaces: lifetimes, mutable references, associated types/constants, generic parameters.

## Control Flow
The test exercises loops, method or function calls, moves/assignments, borrows/reborrows, trait object/projection forms.

## Dependencies
Explicit dependencies include standard library paths, `Vec`/vector allocation.

## Integration Points
Integrated with Rust UI compiletest for MIR borrow checking, region inference, and diagnostics. The compile-only success path is intentional.

## Risks
Small changes to borrow scopes, destructor liveness, or move paths can change the accepted/rejected result.

## Test/Build Signals
Compiletest directives: `@ check-pass`. No inline `//~` diagnostics are present; success or failure is driven by directives and compilation behavior.
