# Research: sources/rust-clippy/clippy_lints/src/methods/utils.rs

## Purpose
Provides shared helper logic for method lints, mainly slice deref analysis, clone/copy necessity, and binding-chain lookup.

## Important APIs/Data Structures
Public helpers are `derefs_to_slice`, `clone_or_copy_needed`, and `get_last_chain_binding_hir_id`. Internal pieces include `pat_bindings` and `CloneOrCopyVisitor`.

## Control Flow
`derefs_to_slice` follows type adjustments to see whether an expression dereferences to a slice. `clone_or_copy_needed` walks expression uses of pattern bindings to determine whether cloned/copied ownership is required. `get_last_chain_binding_hir_id` follows local statement chains to find the final binding in a sequence.

## Dependencies
Uses HIR patterns/statements, expression visitors, type adjustments, `HirId`, and Clippy utility traits.

## Integration Points
Used by neighboring method lint modules such as `unnecessary_filter_map` and ownership-related lints. This file does not emit diagnostics itself.

## Risks
As a shared helper module, overly broad assumptions here can affect multiple lints. Visitor behavior around closures, moves, and pattern destructuring needs careful tests.

## Test/Build Signals
Signals come from downstream lint tests exercising clone/copy removal, slice deref recognition, and chained local bindings.
