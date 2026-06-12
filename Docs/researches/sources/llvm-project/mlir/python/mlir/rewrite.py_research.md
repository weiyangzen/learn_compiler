# Research: sources/llvm-project/mlir/python/mlir/rewrite.py

## Purpose
This module exposes native MLIR Python rewrite bindings. It is a pure re-export wrapper.

## Important APIs/Data Structures
All APIs are imported from `._mlir_libs._mlir.rewrite`. The file defines no local classes, functions, or constants.

## Control Flow
Runtime behavior is limited to importing the native rewrite module and making its symbols available from `mlir.rewrite`.

## Dependencies
The direct dependency is `mlir._mlir_libs._mlir.rewrite`.

## Integration Points
It provides a stable Python import path for rewrite-related native APIs used by tests or clients that manipulate IR rewrites.

## Risks
There is no Python-level adaptation for native API changes. Missing extension symbols surface directly as import errors.

## Test/Build Signals
The main signal is successful import. Functional coverage belongs to native rewrite binding tests and any Python tests that use rewrite APIs.
