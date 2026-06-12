# Research: sources/llvm-project/mlir/unittests/IR/BuiltinDialectVersionTest.cpp

## Purpose
This file tests builtin dialect bytecode version checking by ensuring bytecode with a future builtin dialect version is rejected during parsing.

## Important APIs/Data Structures
Key APIs are `BytecodeWriterConfig`, `setDialectVersion<BuiltinDialect>`, `BuiltinDialectVersion`, `writeBytecodeToFile`, `parseSourceString`, and `ScopedDiagnosticHandler`.

## Control Flow
The test creates an empty module, writes normal bytecode, writes bytecode with builtin dialect version `99`, confirms the outputs differ, installs a diagnostic handler, parses the future-version bytecode, and checks for an error mentioning a newer builtin dialect version.

## Dependencies
Dependencies include bytecode writer, builtin dialect/ops, diagnostics, MLIR context, parser, and gtest.

## Integration Points
The test validates compatibility protection between MLIR bytecode readers and builtin dialect version metadata.

## Risks
The expected diagnostic is substring-based and assumes version `99` remains in the future. If supported versions advance significantly, the fixture may need a higher sentinel.

## Test/Build Signals
Passing tests signal that bytecode encoding records builtin dialect versions and parsing rejects unsupported future builtin dialect bytecode.
