# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgramBase.td

## Purpose
This file defines the base TableGen dialect record for `ml_program`. It establishes the dialect name, C++ namespace, documentation text, and default attribute/type parser-printer behavior.

## Important APIs/data structures
The central definition is `MLProgram_Dialect : Dialect` with name `ml_program` and C++ namespace `::mlir::ml_program`. It enables `useDefaultAttributePrinterParser` and `useDefaultTypePrinterParser`.

## Control flow
TableGen includes `OpBase.td`, declares the dialect record, and is included by MLProgram op, type, and attribute TableGen files so all generated definitions share the same dialect identity.

## Dependencies
The only direct TableGen dependency is MLIR `OpBase.td`. Downstream files depending on this base record inherit the dialect namespace and parser/printer settings.

## Integration points
This base definition is used by `MLProgramOps.td`, `MLProgramAttributes.td`, and `MLProgramTypes.td`. It also feeds generated dialect declarations consumed by `MLProgram.h`.

## Risks
Changing the dialect name or namespace would be ABI/API and textual IR breaking. The description marks the dialect as under active development, so downstream users should not assume long-term stability without version coordination.

## Test/build signals
TableGen generation of ops, attributes, and types validates the dialect record. Parser/printer tests for `ml_program` operations and attributes validate the textual dialect name.
