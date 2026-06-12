# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/PDLToPDLInterp.cpp

## Purpose
Lowers a module of PDL pattern operations into the PDLInterp dialect. It builds one matcher function, creates a nested rewriter module, emits interpreter control flow from the matcher tree, and erases the original `pdl.pattern` operations.

## Important APIs/data structures
`PatternLowering` owns the lowering state: an `OpBuilder`, matcher and rewriter modules, a scoped `Position *` to interpreter `Value` table, failure block stack, `valueToPosition`, location operation tracking, optional pattern config map, and a constraint-result map. Key methods include `lower`, `generateMatcher`, `getValueAt`, `generate` overloads for matcher nodes, and `generateRewriter` overloads for PDL rewrite ops.

## Control Flow
`runOnOperation` creates `pdl_interp::FuncOp` matcher and `pdl_interp` rewriter module, then delegates to `PatternLowering::lower`. `lower` seeds the root position with the matcher argument, asks `MatcherNode::generateMatcherTree` for the predicate tree, emits blocks recursively, and splices the first generated block into the matcher entry. Matcher generation emits failure blocks before positional value materialization so upward traversals preserve existential semantics. Rewrite generation maps PDL values either to constants, match inputs, or newly emitted interpreter ops.

## Dependencies
Uses local `PredicateTree.h`; PDL, PDLInterp, pass infrastructure, `MapVector`, `ScopedHashTable`, `Sequence`, and `TypeSwitch`. It depends on predicate positions and qualifiers declared in the sibling predicate files.

## Integration Points
Public entry is `mlir::createConvertPDLToPDLInterpPass(DenseMap<Operation *, PDLPatternConfigSet *> &)`. It is tied to generated pass definitions from `mlir/Conversion/Passes.h.inc` and to PDLInterp dialect names for matcher and rewriter symbols.

## Risks
Ordering is delicate: constraint result positions require their `ApplyConstraintOp` to have been emitted first. Upward traversal mutates block insertion through `pdl_interp::ForEachOp`; failure stack imbalance would corrupt matcher CFG. Rewriter result type inference has fallback paths but ends in `llvm_unreachable` if verifier assumptions are wrong.

## Test/build signals
Build requires PDL and PDLInterp dialect support plus pass generation. Useful tests should cover custom constraints with results, upward traversal through users, variadic operands/results, native rewrites, DAG rewrites, erase/replace behavior, and pattern config propagation onto `RecordMatchOp`.
