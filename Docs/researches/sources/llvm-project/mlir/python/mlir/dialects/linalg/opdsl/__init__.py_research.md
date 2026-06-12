# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/__init__.py

## Purpose
Package marker for the Linalg OpDSL namespace.

## Important APIs/Data Structures
No local API; submodules provide `lang`, `ops`, and `dump_oplib`.

## Control Flow
No executable local code.

## Dependencies
Python package import semantics only.

## Integration Points
Allows package-relative imports under `mlir.dialects.linalg.opdsl`.

## Risks
Importing the package alone exposes no DSL names.

## Test/Build Signals
Import this package and key submodules.
