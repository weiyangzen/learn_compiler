# Research: sources/rust-clippy/clippy_utils/src/mir/possible_origin.rs

## Purpose
`possible_origin.rs` computes conservative origins for mutable-reference MIR locals. It answers which original locals a `&mut` local may be able to modify after direct borrowing, moving, or casting, and feeds the richer possible-borrower analysis.

## Important APIs/data structures
`PossibleOriginVisitor` owns a `TransitiveRelation` and a reference to the MIR body. `new` constructs an empty visitor. `into_map` expands the relation into an `FxHashMap<Local, DenseBitSet<Local>>`, skipping copy locals and return local zero. The visitor implementation handles assignment rvalues that represent mutable borrows or movement/casting of existing mutable references.

## Control flow
On each MIR assignment, the visitor looks at the lhs local and rvalue. For `Rvalue::Ref` with mutable borrow kind, it adds an edge from the lhs reference local to the borrowed local. For `Rvalue::Use(Operand::Move(...))` and `Rvalue::Cast(_, Operand::Move(...), _)`, it adds an edge from the new lhs local to the moved local. After traversal, `into_map` asks the transitive relation for every non-copy local's reachable origins, removes local zero, and stores non-empty sets.

## Dependencies
This module depends on `TransitiveRelation`, `crate::ty::is_copy`, rustc MIR visitors and rvalue/operand types, `DenseBitSet`, `FxHashMap`, and `LateContext` for copy-type checks.

## Integration points
`PossibleBorrowerMap::new` in `possible_borrower.rs` constructs and runs this visitor before borrower collection. The result lets call analysis infer which original mutable variables may be affected when mutable-reference arguments flow through function calls.

## Risks
The file explicitly documents that not all borrowed origins may be tracked. It only models a narrow set of assignment rvalues and therefore can miss origins through aggregates, projections, complex copies, or other MIR transformations. Skipping copy locals and using transitive reachability are conservative for current callers but may not fit future analyses needing exact alias provenance.

## Test/build signals
Tests should cover `_1 = &mut _2`, moves of mutable references, casts of moved mutable references, transitive origin chains, copy locals ignored, and missing-origin cases causing borrower analysis to stay conservative. Build failures would usually follow rustc changes to `BorrowKind`, `Rvalue::Use`, `Rvalue::Cast`, or MIR visitor signatures.
