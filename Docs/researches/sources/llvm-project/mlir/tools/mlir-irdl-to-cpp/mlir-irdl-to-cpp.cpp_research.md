# Research: sources/llvm-project/mlir/tools/mlir-irdl-to-cpp/mlir-irdl-to-cpp.cpp

## Purpose
This command-line tool reads an MLIR/IRDL module and emits C++ code for IRDL dialect definitions. It supports normal translation, expected-diagnostic verification, and split-input-file processing.

## Important APIs/data structures
- `processBuffer` owns per-buffer parsing and translation.
- `DialectRegistry` registers only `irdl::IRDLDialect`.
- `parseSourceFileForTool` parses an input buffer into an operation.
- `irdl::DialectOp` instances are collected from the parsed `ModuleOp`.
- `irdl::translateIRDLDialectToCpp` performs the actual code generation.
- CLI options include positional input, `-o`, `--verify-diagnostics`, and `--split-input-file`.

## Control flow
`main` delegates to `translateIRDLToCpp`. The tool parses command-line options, opens input and output files, and builds a chunk callback. In split mode, `splitAndProcessBuffer` calls `processBuffer` for each chunk. Otherwise, one buffer is parsed and translated. With diagnostic verification disabled, successful output is kept; with verification enabled, generated output is not committed and expected diagnostics are checked instead.

## Dependencies
The file depends on IRDL dialect definitions, MLIR parser utilities, source-manager diagnostic handlers, file utilities, and `MLIRTargetIRDLToCpp`. It also uses LLVM command-line, memory buffer, source manager, and tool output support.

## Integration points
This is the frontend executable for the IRDL-to-C++ target library. It integrates lit-style `expected-*` diagnostic verification with the same parsing path as normal code generation, and it supports MLIR split-file conventions used in tests.

## Risks
The code assumes the top-level parsed operation is a `ModuleOp`; malformed inputs can fail before translation. The `threadPool` parameter is currently unused, so parallel split processing is not implemented here. In verify-diagnostics mode, translation failures are intentionally ignored in favor of diagnostic verification, which can hide non-diagnostic output issues.

## Test/build signals
Signals include successful parsing of IRDL modules, generated C++ written to `-o`, correct split-input behavior, and expected-diagnostic tests passing with `--verify-diagnostics`.
