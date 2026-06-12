# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/scalar_expr.py

## Purpose
Represents scalar body expressions and assignments in a YAML-friendly form for OpDSL configs.

## Important APIs/Data Structures
`ScalarFn`, `ScalarArg`, `ScalarConst`, `ScalarIndex`, `ScalarExpression`, `ScalarAssign`.

## Control Flow
Comprehension nodes scalarize tensor expressions into tagged scalar objects; YAML serialization emits variant dictionaries consumed by codegen and the Python emitter.

## Dependencies
Comprehension/type symbols and `YAMLObject` helpers.

## Integration Points
Stored in `LinalgStructuredOpConfig.assignments`, dumped by `dump_oplib.py`, and interpreted by `_BodyBuilder`.

## Risks
Circular import relationship with `comprehension.py`; exactly-one-variant checks are runtime only.

## Test/Build Signals
YAML snapshots for args, constants, indices, function calls, function attrs, and assignments.
