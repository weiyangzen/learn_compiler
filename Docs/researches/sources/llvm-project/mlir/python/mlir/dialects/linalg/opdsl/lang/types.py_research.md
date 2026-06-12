# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/types.py

## Purpose
Defines symbolic type variables for OpDSL operand and cast relationships.

## Important APIs/Data Structures
`TypeVar`, expando `TV`, predefined `I32`, `I64`, `F32`, `F64`, and aliases `T`, `U`, `V`.

## Control Flow
Attribute access on `TV` creates or reuses process-global `TypeVar` instances by name; predefined aliases are initialized at import time.

## Dependencies
Python typing only; `Enum` is imported but unused.

## Integration Points
Used by `TensorDef`, `ScalarDef`, type functions, configs, and emitter type mapping.

## Risks
Type variable names are process-global and un-namespaced.

## Test/Build Signals
Identity uniquing tests and emission tests that bind type variables to concrete element types.
