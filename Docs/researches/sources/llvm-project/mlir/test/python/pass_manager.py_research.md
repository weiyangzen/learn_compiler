# Research: sources/llvm-project/mlir/test/python/pass_manager.py

## Purpose
This lit-driven Python test validates the MLIR Python `PassManager` binding surface. It covers construction, C API capsule handoff, textual pipeline parsing, pass insertion, execution on operations, error propagation, operation invalidation after pass execution, IR printing options, tree printing, and statistics.

## Important APIs/data structures
- `Context`, `Operation`, `ModuleOp`, and `FuncOp` provide the Python IR objects under test.
- `PassManager`, `PassManager.parse`, `PassManager.add`, `PassManager.run`, `enable_ir_printing`, and `enable_statistics` are the main binding APIs.
- `_CAPIPtr`, `_testing_release`, and `_CAPICreate` exercise ownership transfer through MLIR C API capsules.
- `MLIRError` and `ValueError` are expected failure channels for runtime pass errors and parser errors.
- The local `run` helper logs a test label, executes a test, collects garbage, and asserts no live `Context` objects remain.

## Control flow
The file executes each test function immediately at module load. Tests construct isolated contexts, parse pass pipelines, run them on small in-memory IR snippets, and use `FileCheck` comments to assert stderr/stdout content. Later tests disable multithreading before IR printing so dump order is stable. The tree-printing test creates a temporary directory, runs printing with a directory target, and walks the generated file tree for deterministic output.

## Dependencies
It depends on MLIR Python bindings from `mlir.ir`, `mlir.passmanager`, `mlir.dialects.func`, and `mlir.dialects.builtin`, plus Python `gc`, `os`, `sys`, and `tempfile`. The test expects core MLIR passes such as `cse`, `canonicalize`, `print-op-stats`, and `normalize-memrefs` to be registered in the test environment.

## Integration points
This test integrates the Python pass manager bindings with MLIR's pass pipeline parser, pass execution engine, diagnostic formatting, operation lifetime invalidation, IR printer infrastructure, and lit/FileCheck. It also validates that textual pass pipelines round-trip to the same canonical string visible through `PassManager.__str__`.

## Risks
The assertions are sensitive to diagnostic wording, pass display names, canonical pipeline spelling, and IR dump formatting. Operation invalidation is partly tested through explicit `_set_invalid()` calls, so binding-level invalidation behavior must remain aligned with C++ lifetime rules. Tree-printing output can become unstable if pass naming or directory layout changes.

## Test/build signals
The `# RUN: %PYTHON %s 2>&1 | FileCheck %s` line is the primary signal. Passing output requires all embedded `CHECK` patterns to match, including failure diagnostics, pass dumps, statistics headers, and generated tree-printing paths.
