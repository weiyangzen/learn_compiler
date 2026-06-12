# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/__init__.py

## Purpose
Re-exports the OpDSL language API from `dsl.py`.

## Important APIs/Data Structures
Wildcard import of `.dsl`.

## Control Flow
Importing this module imports `dsl.py` and its transitive comprehension/config/emitter stack.

## Dependencies
Direct dependency on `.dsl`; indirect dependency on all OpDSL language modules and MLIR IR.

## Integration Points
Used by core named ops and user DSL modules as `from ...lang import *`.

## Risks
Public surface is coupled to wildcard imports and transitive import health.

## Test/Build Signals
Import `lang` and access representative names such as `linalg_structured_op`, `TensorDef`, `D`, `S`, and `TV`.
