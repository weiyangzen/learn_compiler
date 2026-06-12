# Research: sources/llvm-project/mlir/test/python/develoment_files.py

## Purpose
This Python smoke test verifies that MLIR Python development files expose include and library directories containing expected C API headers and Python CAPI libraries.

## Important APIs/Data Structures
The test imports `get_include_dirs` and `get_lib_dirs` from `mlir._mlir_libs`. It checks for `mlir-c/IR.h` under the first include directory and scans the first library directory for a filename containing `MLIRPythonCAPI`.

## Control Flow
The script runs under `%PYTHON`. It builds the expected header path, asserts the file exists, lists available libraries, and asserts a matching library name is present. Failures are assertion failures with diagnostic messages.

## Dependencies
It depends on the installed or built MLIR Python package layout, filesystem visibility of development headers/libraries, and Python's `os` module.

## Integration Points
This test connects Python package metadata to downstream extension development. Consumers embedding or extending MLIR Python need these include and library paths to be discoverable.

## Risks
The filename search is intentionally platform-tolerant but assumes the first include/lib directory is the right one. The source filename appears to contain a typo, `develoment_files.py`, which may be intentional for compatibility with existing test lists.

## Test/Build Signals
The run line is `%PYTHON %s 2>&1`. Passing means the package reports usable development include and library directories.
