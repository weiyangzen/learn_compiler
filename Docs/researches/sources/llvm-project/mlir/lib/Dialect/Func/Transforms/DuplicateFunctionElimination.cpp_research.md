# Research: sources/llvm-project/mlir/lib/Dialect/Func/Transforms/DuplicateFunctionElimination.cpp

## Purpose
This file implements a pass that removes duplicate non-declaration `func.func` operations by identifying structurally equivalent functions and redirecting symbol uses to a representative.

## Important APIs/data structures
`DuplicateFuncOpEquivalenceInfo` customizes hashing and equality for `func::FuncOp` in a `DenseSet`. `DuplicateFunctionEliminationPass` derives from generated `DuplicateFunctionEliminationPassBase`.

## Control flow
The hash function combines all function attributes except the symbol name and hashes the function body operations using `OperationEquivalence` while ignoring operand/result hash values and locations. Equality rejects declarations, tombstone/empty keys, mismatched discardable attributes, mismatched properties after clearing `sym_name`, and non-equivalent regions. The pass walks the module, inserts each function into the uniqueness set, records the representative for each symbol, and collects duplicates. It then builds a `SymbolUserMap`, replaces all uses of duplicate functions with representative symbols, and erases the duplicates.

## Dependencies
The file depends on Func ops, generated Func transform pass declarations, symbol user utilities, and MLIR operation equivalence utilities.

## Integration points
The pass operates at module scope and updates symbol users across the module, making it useful after transformations that clone or generate identical functions.

## Risks
Equivalence ignores locations and symbol names but requires region equivalence and matching non-symbol properties. Declarations are never deduplicated. Symbol replacement assumes all users are represented in `SymbolUserMap`; unusual symbol references must participate correctly in MLIR symbol use infrastructure.

## Test/build signals
The file builds into `MLIRFuncTransforms`. Tests should include identical functions with different names, functions differing only by location, functions with different discardable attrs/properties/bodies, declarations, and call/user rewriting after elimination.
