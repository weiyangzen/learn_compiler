# Research: sources/llvm-project/mlir/lib/Tools/mlir-query/MlirQueryMain.cpp

## Purpose
This file implements the main driver routine for the `mlir-query` test-case query tool. It parses command-line options, reads an MLIR input file, builds a query session, and either runs supplied commands or starts an interactive query shell.

## Important APIs/data structures
The exported function is `mlir::mlirQueryMain(int argc, char **argv, MLIRContext &context, const mlir::query::matcher::Registry &matcherRegistry)`. It uses `mlir::query::QuerySession`, `mlir::query::parse`, `mlir::query::complete`, and `llvm::LineEditor`. Important options include `-c`, positional input filename, `-no-implicit-module`, and `-allow-unregistered-dialect`.

## Control Flow
The driver hides unrelated options, initializes LLVM, parses command-line options, handles `-h`, warns when reading stdin from a displayed terminal, opens the input file, and parses it as either an arbitrary operation or implicit `ModuleOp`. It constructs a `QuerySession`; if `-c` commands are present, it parses and runs each command in order and fails on command failure. Otherwise, it starts a line editor with completion and repeatedly parses/runs entered queries until EOF or session termination.

## Dependencies
It depends on MLIR parser, builtin ops, query library APIs, file utilities, LLVM line editor, command-line support, process utilities, and source manager support.

## Integration Points
The matcher registry is supplied by the caller, making this file independent of the specific matcher set. `CMakeLists.txt` links `MLIRQueryLib` against `MLIRQuery` and LLVM line editor support.

## Risks
The no-command path is interactive and may appear blocked if stdin is not intended for terminal use; the file mitigates this with a warning only for `-`. Command failures abort batch mode, while interactive failures are ignored after printing query output. Allowing unregistered dialects changes parser behavior and can mask missing dialect registration.

## Test/build signals
Batch tests should use `-c` for deterministic output. Tests should cover implicit versus no implicit module parsing, unregistered dialect behavior, stdin diagnostics, command failure, and completion availability in interactive mode where practical.
