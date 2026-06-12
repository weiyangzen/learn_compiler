# Research: sources/llvm-project/mlir/test/python/ir/exception.py

## Purpose
This test verifies MLIR Python exception formatting, diagnostic capture, and error propagation when parsing or emitting diagnostics fails.

## Important APIs/Data Structures
It uses `Context`, `Location`, `Module.parse`, diagnostic-backed Python exceptions, and error diagnostics emitted through MLIR parsing or explicit diagnostic APIs.

## Control Flow
The `run` helper labels tests and runs them in fresh contexts. One test triggers parser errors and prints the caught exception. Another checks diagnostic emission output and confirms notes/error text appear as expected.

## Dependencies
The file imports `gc` and `mlir.ir`. It depends on MLIR parser diagnostics and Python exception conversion preserving enough location/message information for FileCheck.

## Integration Points
The file connects MLIR diagnostic emission to Python exceptions, which is used by all higher-level APIs that parse or construct invalid IR.

## Risks
Diagnostic text and location formatting are brittle. The key behavioral risk is losing diagnostic context or failing to clear exception state after handled errors.

## Test/Build Signals
The file runs with `%PYTHON %s | FileCheck %s`. `CHECK-LABEL` sections assert exception text and diagnostic output.
