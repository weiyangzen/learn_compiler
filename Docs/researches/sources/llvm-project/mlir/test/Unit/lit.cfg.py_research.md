# Research: sources/llvm-project/mlir/test/Unit/lit.cfg.py

## Purpose

Configures the MLIR unit-test suite for lit.

## Important APIs and Data Structures

Sets `config.name`, `config.suffixes`, `config.test_exec_root`, `config.test_source_root`, and `lit.formats.GoogleTest`; propagates temp, home, and sanitizer environment variables.

## Control Flow

lit loads this Python config, points test discovery at the built `unittests` tree, runs GoogleTest binaries under the configured build mode, and forwards selected environment variables.

## Dependencies

Depends on Python, lit, `lit.formats.GoogleTest`, MLIR/LLVM build configuration variables, and environment variables for temporary directories and sanitizers.

## Integration Points

Connects compiled MLIR unit tests to `llvm-lit` while keeping source-tree lit tests separate from binary GoogleTest execution.

## Risks

Incorrect exec/source roots can make unit tests disappear. Environment propagation is platform-sensitive, especially Windows temp handling and sanitizer symbolizer paths.

## Test and Build Signals

Signal is successful `llvm-lit` discovery/execution of the `MLIR-Unit` suite and correct sanitizer/temp environment behavior.
