# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/SparseAssembler.cpp

## Purpose

`SparseAssembler.cpp` provides rewrite patterns that wrap public functions using sparse tensor types with external storage-field signatures. The original function is made private, and a new public wrapper assembles sparse tensor inputs before calling it and disassembles sparse tensor results after the call.

## Important APIs/data structures

- `convTypes()` converts function input/output type ranges by expanding sparse ranked tensor types into position, coordinate, and value storage tensors or memrefs.
- `convVals()` converts actual SSA values by inserting `sparse_tensor.assemble`, `sparse_tensor.disassemble`, or direct `ToPositionsOp`/`ToCoordinatesOp`/`ToValuesOp` extraction for direct outputs.
- `SparseFuncAssembler` is an `OpRewritePattern<func::FuncOp>` that creates wrappers for public functions with sparse tensor annotations.
- `populateSparseAssembler(RewritePatternSet &patterns, bool directOut)` registers the rewrite pattern.

## Control Flow

The pattern only matches non-private `func::FuncOp`s. It computes converted input/output signatures and extra output buffer types, then exits if no sparse tensor types were found. On match, it renames the original function to `_internal_<name>` and marks it private. It creates a new public function with the original name and externalized signature, builds an entry block, assembles sparse inputs, calls the private original, converts sparse outputs back to external fields, and returns the converted results.

For non-direct outputs, sparse result fields are materialized by `DisassembleOp` with caller-provided extra output tensors and count results discarded. For direct outputs, storage fields are obtained with `ToPositionsOp`, `ToCoordinatesOp`, and `ToValuesOp`. The pattern also migrates the LLVM C-wrapper attribute from the original function to the wrapper.

## Dependencies

The file depends on sparse tensor codegen utilities, sparse tensor IR ops, storage layout/type helpers, sparse tensor transform pass declarations, func ops, LLVM dialect attributes, pattern rewriting, and field enumeration from `foreachFieldAndTypeInSparseTensor()`.

## Integration Points

This pass bridges public function ABI expectations with internal sparse tensor values. It relies on `AssembleOp`/`DisassembleOp` verification and on storage layout field ordering from `SparseTensorDialect.cpp`. It is populated through the sparse tensor transform library and pass infrastructure.

## Risks

Function renaming must avoid collisions with existing `_internal_...` symbols. Type and value conversion must stay exactly aligned with storage layout enumeration, including COO and direct-output variants. The rewrite assumes public entry functions are the ABI boundary; private functions are skipped. Attribute migration for C wrappers is necessary to keep external ABI behavior on the new wrapper.

## Test/build signals

Signals include wrapper-generation tests for sparse inputs, sparse outputs, mixed dense/sparse signatures, direct and non-direct output modes, C-wrapper attribute migration, and verifier checks for emitted assemble/disassemble ops. Build signals include linking against sparse tensor transforms and func/LLVM dialect support.
