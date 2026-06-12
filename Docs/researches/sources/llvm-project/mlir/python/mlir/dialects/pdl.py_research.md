# Research: sources/llvm-project/mlir/python/mlir/dialects/pdl.py

## Purpose
Customizes PDL dialect bindings with constructors that infer PDL handle/result types and region helpers.

## Important APIs/Data Structures
Replacement attribute/operand/operation/pattern/replace/result/rewrite/type ops, `pattern`, `rewrite`, and `op_t`.

## Control Flow
Normalizes optional values and mappings, infers PDL result types, appends pattern/rewrite blocks where needed, and delegates to generated constructors.

## Dependencies
`_pdl_ops_gen`, `_mlirDialectsPDL`, `OperationType`, MLIR IR, `region_op`, and ODS value helpers.

## Integration Points
Main Python API for creating PDL patterns and rewrites.

## Risks
`pattern` wraps the generated base class; rewrite `body` assumes a block has been added; mapping order affects attribute order.

## Test/Build Signals
Create PDL attributes, operands, operations with attributes, patterns, rewrites, replacements, results, and type/range ops.
