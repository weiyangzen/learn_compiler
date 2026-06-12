# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/IR/EmitCBase.td

## Purpose
Defines base metadata for the EmitC dialect.

## Important APIs/Data Structures
`EmitC_Dialect` names the dialect `emitc`, sets C++ namespace `::mlir::emitc`, describes it as a dialect for generating C/C++, enables a constant materializer, and uses default type and attribute parsers/printers.

## Control Flow
TableGen imports this definition into EmitC ops, types, attributes, and interface generation.

## Dependencies
Depends on MLIR `OpBase.td`.

## Integration Points
Included by EmitC TableGen files and reflected in generated dialect declarations used by `EmitC.h`.

## Risks
Changing dialect name or namespace is a broad IR/API compatibility break. Default parser/printer settings assume all custom syntax is correctly supplied by generated or implemented hooks.

## Test/Build Signals
Build signals are generated EmitC dialect declarations. Parser/printer tests verify dialect-level registration and default type/attribute parsing.
