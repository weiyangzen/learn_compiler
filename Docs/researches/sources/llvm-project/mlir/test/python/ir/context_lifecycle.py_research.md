# Research: sources/llvm-project/mlir/test/python/ir/context_lifecycle.py

## Purpose
This file stress-tests Python `Context` lifetime handling and reference ownership. Its goal is to catch crashes or leaks when contexts and dependent objects are repeatedly created and collected.

## Important APIs/Data Structures
The important binding object is `mlir.ir.Context`. The test also relies on Python `gc` and weak object lifetime behavior rather than specific MLIR IR constructs.

## Control Flow
The script creates contexts in scoped patterns, drops references, and explicitly invokes garbage collection. Unlike FileCheck tests, it primarily succeeds by completing without crashing or assertion failures.

## Dependencies
It imports `gc` and `mlir.ir`. The correctness signal depends on CPython object finalization and the MLIR binding's internal reference-counting of context wrappers.

## Integration Points
The test integrates Python object lifetime with MLIR context allocation/destruction. Other IR objects in the bindings are context-owned, so this lifecycle behavior underpins all Python IR tests.

## Risks
Reference cycles, double-free, context destruction while dependent wrappers still exist, and delayed finalization are the main risks. This test can miss logical errors that do not manifest as crashes.

## Test/Build Signals
The lit directive is `# RUN: %PYTHON %s` without FileCheck. Passing means the process exits successfully after forced garbage collection.
