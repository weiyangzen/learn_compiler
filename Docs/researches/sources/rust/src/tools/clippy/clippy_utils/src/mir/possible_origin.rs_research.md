# Research: sources/rust/src/tools/clippy/clippy_utils/src/mir/possible_origin.rs

## Purpose

`possible_origin.rs` computes conservative origins for mutable-reference MIR locals. It identifies which original locals a `&mut` local may be able to modify after direct borrowing, moving, or casting, and feeds the possible-borrower analysis.

## Important APIs/data structures

- `PossibleOriginVisitor` owns a `TransitiveRelation` and a reference to the MIR body.
- `new` constructs an empty visitor for a body.
- `into_map` expands the relation into an `FxHashMap<Local, DenseBitSet<Local>>`, skipping copy locals and return local zero.
- The visitor implementation handles assignment rvalues that represent mutable borrows or movement/casting of existing mutable references.

## Control flow

On each MIR assignment, the visitor reads the lhs local and matches the rvalue. For `Rvalue::Ref` with mutable borrow kind, it records an edge from the lhs reference local to the borrowed local. For `Rvalue::Use(Operand::Move(...))` and `Rvalue::Cast(_, Operand::Move(...), _)`, it records an edge from the new lhs local to the moved local. After traversal, `into_map` computes transitive reachability for every non-copy local, removes local zero, and stores non-empty origin sets.

## Dependencies

This module depends on `TransitiveRelation`, `crate::ty::is_copy`, rustc MIR visitors and rvalue/operand types, `DenseBitSet`, `FxHashMap`, and `LateContext` for copy-type checks.

## Integration points

`PossibleBorrowerMap::new` in `possible_borrower.rs` constructs and runs this visitor before borrower collection. The origin map lets call analysis infer which original mutable variables may be affected when mutable-reference arguments flow through function calls.

## Risks

The file explicitly notes that not all borrowed origins may be tracked. It only models a narrow set of assignment rvalues and can miss origins through aggregates, projections, copies, or other MIR transformations. Skipping copy locals and using transitive reachability are appropriate for current borrower analysis but may not fit future callers needing exact alias provenance.

## Test/build signals

Good tests cover `_1 = &mut _2`, moves of mutable references, casts of moved mutable references, transitive origin chains, copy locals ignored, and missed-origin cases causing the borrower analysis to stay conservative. Build failures would usually follow rustc changes to `BorrowKind`, `Rvalue::Use`, `Rvalue::Cast`, operands, or MIR visitor signatures.
