# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/ops/__init__.py

## Purpose
Package marker for bundled OpDSL operation libraries.

## Important APIs/Data Structures
No local API; `core_named_ops.py` contains the definitions.

## Control Flow
No executable local code.

## Dependencies
Python package semantics only.

## Integration Points
Enables imports such as `.ops.core_named_ops` from the OpDSL package.

## Risks
Does not re-export core ops; callers must import concrete modules.

## Test/Build Signals
Import package and `core_named_ops`.
