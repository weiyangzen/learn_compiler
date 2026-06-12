# Research: sources/llvm-project/mlir/include/mlir/IR/IntegerSet.h

## Purpose
`IntegerSet.h` declares `mlir::IntegerSet`, the IR-level representation of conjunctions of affine equality and inequality constraints over integer lattice points. It is used for constructs such as `affine.if` and operation attributes. The class is immutable like `AffineMap` and is explicitly not intended to be the analysis data structure for set operations, emptiness checking, or constraint solving.

## Important APIs/Data Structures
- `IntegerSet` wraps a `detail::IntegerSetStorage *` implementation pointer.
- `IntegerSet::get` constructs a set from dimension count, symbol count, affine constraint expressions, and equality flags.
- `getEmptySet` constructs the canonical empty set by creating the impossible constraint `1 == 0`.
- Query APIs include `getNumDims`, `getNumSymbols`, `getNumInputs`, `getNumConstraints`, `getNumEqualities`, `getNumInequalities`, `getConstraints`, `getConstraint`, `getEqFlags`, and `isEq`.
- `replaceDimsAndSymbols` substitutes dimension and symbol expressions and returns a new set with caller-provided result arity.
- `walkExprs`, `print`, `dump`, opaque pointer conversion, `hash_value`, and `DenseMapInfo<IntegerSet>` support inspection and use in LLVM containers.

## Control Flow
Clients construct an immutable set through `get` or `getEmptySet`, then inspect constraints and equality flags by index. Substitution builds a new set rather than mutating the existing one. Walking traverses every affine expression node in postorder. Equality and hashing use implementation pointer identity, consistent with uniqued or storage-owned immutable IR objects.

## Dependencies
The file includes `mlir/IR/AffineExpr.h` and LLVM `ArrayRef`. It depends on `MLIRContext`, affine expression construction such as `getAffineConstantExpr`, raw output streams, `function_ref`, and `detail::IntegerSetStorage` implemented outside this header.

## Integration Points
Integer sets are consumed by affine dialect operations and by any operation attribute that encodes affine constraints. They integrate with MLIR parsing/printing, context-owned affine expression uniquing, C API opaque pointer handling, and LLVM `DenseMap`. Analysis code that needs mathematical operations is directed to `FlatAffineValueConstraints` rather than this IR wrapper.

## Risks
Pointer-identity equality can surprise callers expecting structural equality when sets are not uniqued above the implementation threshold. The class may represent only a small number of constraints efficiently; using it as an analysis engine is discouraged. `replaceDimsAndSymbols` requires callers to provide correct result dimension and symbol counts, so substitution mistakes can produce malformed or semantically unintended sets.

## Test/Build Signals
Tests should cover construction, empty-set recognition, equality/inequality counts, equality flag indexing, expression walking order, substitution behavior, printing, and `DenseMap` use. Affine parser/printer tests provide integration coverage. Analysis tests should avoid treating this class as a substitute for constraint-system utilities.
