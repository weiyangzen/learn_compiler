# Research: sources/llvm-project/mlir/test/CAPI/lit.local.cfg

## Purpose
This lit configuration file enables C source files as tests in the MLIR CAPI test directory.

## Important APIs/Data Structures
It mutates `config.suffixes`, adding the string `".c"`.

## Control Flow
When lit loads the local configuration, it executes the single statement so `.c` files are discovered as test files.

## Dependencies
The file depends on lit's injected `config` object and its `suffixes` collection.

## Integration Points
It connects C API test sources containing `RUN:` lines to lit discovery. Without this suffix entry, the C test files in this directory would not be selected by suffix-based discovery.

## Risks
The configuration is intentionally broad for the directory: any `.c` file placed here can become a lit test if it contains directives. Misplaced helper-only C files may need separate exclusion handling.

## Test/Build Signals
The signal is lit discovering and executing `.c` tests in `mlir/test/CAPI`. There is no direct output from this config file.
