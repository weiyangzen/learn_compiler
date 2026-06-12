# Research: sources/rust/src/tools/clippy/clippy_utils/src/mir/possible_borrower.rs

## Purpose

`possible_borrower.rs` computes a conservative map from each MIR local to the locals that may borrow from it, directly or transitively, and filters that map by liveness at query time. It supports lints that need to know whether only expected borrowers of a value are alive at a specific MIR location.

## Important APIs/data structures

- `PossibleBorrowerVisitor` walks MIR assignments and call terminators to populate a `TransitiveRelation` of `borrowed -> borrower`.
- `PossibleOriginVisitor` input supplies possible mutable origins for mutable-reference locals.
- `ContainsRegion` is a type visitor that detects whether a type contains any region.
- `rvalue_locals` extracts local operands from selected rvalue shapes.
- Public `PossibleBorrowerMap` stores `map: FxHashMap<Local, DenseBitSet<Local>>`, a `MaybeStorageLive` `ResultsCursor`, and reusable `DenseBitSet` caches.
- Query APIs are `new`, `only_borrowers`, `bounded_borrowers`, and `local_is_alive_at`.

## Control flow

`PossibleBorrowerMap::new` runs `PossibleOriginVisitor` over the MIR body, computes `MaybeStorageLive` to a fixpoint, then runs `PossibleBorrowerVisitor`. Assignment visits add direct edges for `Rvalue::Ref` and `Rvalue::CopyForDeref`. Other rvalues add operand-local edges to the lhs only when the lhs type contains a region. Call terminator visits split mutable-reference arguments from other local arguments; when the destination type contains a region, or mutable arguments have known origins, the visitor links argument locals to possible mutable variables or destination locals.

After traversal, `into_map` expands transitive reachability for every non-copy local except local zero and stores non-empty borrower sets. `bounded_borrowers` seeks the liveness cursor to just after a location, intersects possible borrowers with live locals, checks that all required `below` locals are present, removes allowed `above` locals, and succeeds only if no unexpected borrower remains. `only_borrowers` calls `bounded_borrowers` with the same exact lower and upper set.

## Dependencies

The module depends on `possible_origin::PossibleOriginVisitor`, `transitive_relation::TransitiveRelation`, `crate::ty::is_copy`, rustc MIR visitors, MIR rvalues and terminators, `Mutability`, type walking APIs, `MaybeStorageLive` dataflow, `DenseBitSet`, `FxHashMap`, `LateContext`, and `Cow`.

## Integration points

`mir/mod.rs` re-exports `PossibleBorrowerMap`. MIR-backed lints such as redundant clone checks can use it when an optimization is valid only if currently live borrowers of a local are known and bounded. The liveness cursor allows repeated location queries without rebuilding the map.

## Risks

This is not a borrow checker; it is a conservative lint analysis. Calls are approximated by assuming returned lifetime-bearing values may borrow from arguments, and mutable origins are tracked only through selected assignment forms. Query results depend on `MaybeStorageLive`, not semantic borrow liveness, so false negatives are expected. Copy locals are skipped, and reusable bitset caches make query methods require mutable access.

## Test/build signals

Useful tests include direct borrows, transitive borrows, mutable-reference moves and casts, calls returning lifetime-bearing values, dead borrowers filtered by location, copy locals skipped, required borrowers missing, and unexpected live borrowers causing rejection. Build failures are likely when rustc changes MIR rvalue, operand, terminator, dataflow, or type visitor APIs.
