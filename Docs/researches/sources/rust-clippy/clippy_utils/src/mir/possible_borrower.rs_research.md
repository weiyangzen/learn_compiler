# Research: sources/rust-clippy/clippy_utils/src/mir/possible_borrower.rs

## Purpose
`possible_borrower.rs` computes a conservative map from each MIR local to the locals that may borrow from it, directly or transitively, and filters that map by liveness at query time. It supports lints that need to know whether only expected borrowers of a value are alive at a MIR location.

## Important APIs/data structures
`PossibleBorrowerVisitor` walks MIR assignments and calls to populate a `TransitiveRelation` of `borrowed -> borrower`. It also receives possible mutable origins from `PossibleOriginVisitor`. `ContainsRegion` is a type visitor that detects lifetimes in types. `rvalue_locals` extracts local operands from selected rvalue shapes. Public `PossibleBorrowerMap` stores `map: FxHashMap<Local, DenseBitSet<Local>>`, a `MaybeStorageLive` `ResultsCursor`, and reusable bitset caches. Its query APIs are `new`, `only_borrowers`, `bounded_borrowers`, and `local_is_alive_at`.

## Control flow
`PossibleBorrowerMap::new` first runs `PossibleOriginVisitor` over the MIR body, then computes `MaybeStorageLive` dataflow to a fixpoint, then runs `PossibleBorrowerVisitor`. During assignment visits, references and `CopyForDeref` add a direct borrowed-local to lhs edge. Other rvalues only contribute edges when the lhs type contains regions, in which case all non-self operand locals may be treated as origins. During call terminators, the visitor separates mutable-reference arguments from other locals; if the destination type contains a region, or mutable arguments have known origins, it links all argument locals to those possible mutable variables or destination locals. `into_map` expands the transitive relation for every non-copy local except return local zero.

`bounded_borrowers` seeks liveness to just after a location, intersects the possible borrowers for `borrowed` with currently live locals, verifies all `below` locals are present, removes all `above` locals, and succeeds only if no unexpected borrower remains. `only_borrowers` is the exact-set wrapper.

## Dependencies
The module depends on `PossibleOriginVisitor`, `TransitiveRelation`, `crate::ty::is_copy`, rustc MIR visitors, MIR rvalues/terminators, `Mutability`, type walking APIs, `MaybeStorageLive` dataflow, `DenseBitSet`, `FxHashMap`, `LateContext`, and `Cow`.

## Integration points
The public type is re-exported by `mir/mod.rs`. It is designed for MIR-backed lints such as redundant clone checks where an optimization is valid only if the currently live borrowers of a local are known and bounded. The dataflow cursor lets queries be repeated across locations without rebuilding the map.

## Risks
The analysis is conservative and not a full borrow checker. Calls are approximated by assuming returned lifetime-bearing values may borrow from arguments, and mutable origins are tracked only through selected assignment forms. Copy locals are skipped, which is appropriate for borrower tracking but can hide relationships if a type's copy-ness or region contents are misclassified. Query results depend on `MaybeStorageLive`, not semantic borrow liveness, so false negatives are expected. Reusable bitset caches make the map mutable for queries and should not be shared without synchronization.

## Test/build signals
Good tests include direct borrows, transitive borrows, mutable-reference moves/casts, calls returning lifetime-bearing values, dead borrowers filtered by location, copy locals skipped, and unexpected live borrowers causing rejection. Build failures are likely when rustc MIR rvalue, operand, dataflow, or type visitor APIs change.
