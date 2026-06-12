# Research: sources/rust/compiler/rustc_mir_transform/src/check_packed_ref.rs

## Purpose
This MIR lint rejects taking references to unaligned fields inside packed types. Such references would violate Rust's alignment guarantees even if the source expression is otherwise syntactically reachable.

## Important APIs/data structures
`CheckPackedRef` implements `MirLint`. `PackedRefChecker` is a MIR `Visitor` holding the body, `TyCtxt`, typing environment, and current `SourceInfo`. It uses `PlaceContext::is_borrow`, `util::place_unalignment`, `errors::UnalignedPackedRef`, and `span_bug!` for impossible builtin-derive cases.

## Control flow
The visitor updates its current `SourceInfo` when entering each statement or terminator, then visits places. For any place in a borrow context, it asks `place_unalignment` whether the place is unaligned due to packing. If the current body belongs to a builtin-derived impl, it raises an internal compiler bug, because derived code should avoid creating such references. Otherwise it emits an unaligned packed reference error with the packed ADT description and alignment.

## Dependencies
The lint depends on MIR visitor place contexts, rustc type context and typing environment, packed-place analysis in `crate::util`, local diagnostics, and trait-impl metadata.

## Integration points
It runs as a lint/error pass over MIR and complements `AddMovesForPackedDrops`, which rewrites drops from packed fields. This pass handles references, not raw-pointer UB instrumentation.

## Risks
Accurate source info is maintained manually; if the visitor reports after nested traversal with stale source info, diagnostics could point to the wrong statement. Builtin-derived impl detection intentionally ICEs if derive output is invalid, so derive transformations must remain aligned with this check. The logic depends on `place_unalignment` to recognize all relevant projections.

## Test/build signals
Tests should include borrowing fields from `repr(packed)` structs, nested packed fields, builtin derives on packed types, and non-borrow uses that should not trigger this lint. Diagnostics should include the correct source span, type description, and required alignment.
