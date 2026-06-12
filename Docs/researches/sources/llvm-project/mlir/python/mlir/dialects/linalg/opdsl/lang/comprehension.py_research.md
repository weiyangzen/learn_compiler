# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/comprehension.py

## Purpose
Defines the OpDSL AST for tensor comprehensions, operands, functions, reductions, and operation metadata.

## Important APIs/Data Structures
`TensorExpression`, `TensorUse`, `TensorFn`, `TensorReduceFn`, `const`, `index`, function namespaces, `OperandDef`, `TensorDef`, `ScalarDef`, attr defs, `Comprehension`, `LinalgOpDef`.

## Control Flow
Decorated function defaults register operands; tensor indexing creates `TensorUse`; assignment creates `Comprehension`; in-place add creates reduction nodes; later passes collect uses and scalarize expressions.

## Dependencies
MLIR IR for constant formatting, affine/type/scalar/YAML helpers, `Enum`, and typing collections.

## Integration Points
Semantic core consumed by `dsl.py`, `config.py`, `emitter.py`, and `core_named_ops.py`.

## Risks
Relies on Python assignment/in-place operator protocol; validation is runtime; global affine/type names can affect assumptions.

## Test/Build Signals
Create copy/matmul/reduction/indexed comprehensions, validate operand ordering, collected dims, metadata, and scalarized assignments.
