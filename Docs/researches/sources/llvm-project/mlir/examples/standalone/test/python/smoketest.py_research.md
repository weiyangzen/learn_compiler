# Research: sources/llvm-project/mlir/examples/standalone/test/python/smoketest.py

## Purpose
Python smoke test for the standalone Python package, dialect registration, generated op bindings, custom type binding, overload dispatch, and coexistence with the core `mlir` package.

## Important APIs/Data Structures
Imports `mlir_standalone.ir`, `standalone_nanobind`, `Module.parse`, `CustomType.get`, `print_fp_type`, and finally imports from `mlir.ir`.

## Control Flow
The test prints a banner, creates an MLIR context, registers dialects, parses IR containing `arith.constant` and `standalone.foo`, prints it for FileCheck, creates and prints a custom type, calls three overloaded floating-point helpers, then imports the regular MLIR package and checks for absence of nanobind duplicate-type warnings.

## Dependencies
Depends on built `StandalonePythonModules`, MLIR Python runtime, FileCheck comments, and stderr capture from the RUN line.

## Integration Points
Run by lit when Python bindings are enabled; validates the package assembled by `python/CMakeLists.txt`.

## Risks
Sensitive to PYTHONPATH, nanobind domain collisions, and textual IR output changes.

## Test/Build Signals
FileCheck matches the banner, IR, custom type, fp16/fp32/fp64 messages, and no duplicate registration warning.
