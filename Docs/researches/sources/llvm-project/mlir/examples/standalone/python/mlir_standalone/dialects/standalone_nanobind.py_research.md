# Research: sources/llvm-project/mlir/examples/standalone/python/mlir_standalone/dialects/standalone_nanobind.py

## Purpose
Python facade module that combines generated standalone op bindings with symbols from the nanobind extension submodule.

## Important APIs/Data Structures
Wildcard imports from `._standalone_ops_gen` and `.._mlir_libs._standaloneDialectsNanobind.standalone`.

## Control Flow
Importing this module first loads generated Python op classes, then imports native extension-provided dialect registration, custom type, and helper functions.

## Dependencies
Depends on generated `_standalone_ops_gen.py` and built native extension package `_mlir_libs._standaloneDialectsNanobind`.

## Integration Points
Used by the Python smoketest as `from mlir_standalone.dialects import standalone_nanobind as standalone_d`.

## Risks
Wildcard imports can mask symbol provenance. Import fails if either generated bindings or native extension are missing from the package tree.

## Test/Build Signals
Import succeeds and exposes `register_dialects`, `CustomType`, `print_fp_type`, and generated op classes.
