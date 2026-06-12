# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/doctests.py

## Purpose
This file runs doctests embedded in core linalg OpDSL support modules. It exists to ensure documentation examples for affine and type helper APIs remain executable.

## Important APIs/data structures
The test uses Python `doctest`, `importlib.import_module`, and two module names: `mlir.dialects.linalg.opdsl.lang.affine` and `mlir.dialects.linalg.opdsl.lang.types`.

## Control flow
`test_module` prints the module name, imports it dynamically, and runs `doctest.testmod` with `verbose=True`, `raise_on_error=True`, and `report=True`. The two target modules are tested sequentially at module import time.

## Dependencies
Dependencies are Python standard-library `doctest` and `importlib`, plus installed MLIR Python linalg OpDSL modules.

## Integration points
This test ties examples in library docstrings to the lit suite. It is not checking IR text directly; instead it validates that documented expression/type snippets still match their expected interactive output.

## Risks
Docstring examples are sensitive to repr/str formatting and importability of the target modules. Because `raise_on_error=True`, the first doctest failure aborts the script.

## Test/build signals
The lit command is `%PYTHON %s`. There is no FileCheck; success is process exit 0 after verbose doctest execution for both modules.
