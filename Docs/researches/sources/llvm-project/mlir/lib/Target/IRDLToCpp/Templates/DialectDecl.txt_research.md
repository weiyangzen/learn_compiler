# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/DialectDecl.txt

## Purpose
Template for generated dialect class declarations, including namespace wrapping, constructor/destructor declarations, dialect namespace accessor, and type parser/printer overrides.

## Important APIs/data structures
Expands placeholders such as `__NAMESPACE_OPEN__`, `__DIALECT_CPP_NAME__`, `__DIALECT_NAME__`, and `__NAMESPACE_PATH__`, and emits `MLIR_DECLARE_EXPLICIT_TYPE_ID` for the dialect class.

## Control Flow
Rendered during declaration generation after dialect-level dictionary keys are populated. The generated class is friend to `MLIRContext`, initializes through a private constructor, and exposes parse/print hooks for generated types.

## Dependencies
Assumes MLIR `Dialect`, `MLIRContext`, `DialectAsmParser`, `DialectAsmPrinter`, `Type`, and LLVM `StringLiteral` symbols are visible in the consumer's generated include context.

## Integration Points
Pairs with `DialectDef.txt` for definitions and with `TypeDef.txt` for the parser/printer implementations declared here.

## Risks
The template only declares type parsing/printing, so generated dialects without proper type definitions still need the matching definition template. Any missing placeholder causes a debug-only failure in the templater and may silently render empty data in release builds.

## Test/build signals
Compile signals include successful dialect type ID declaration and matching definition. Translation tests should check the generated class name, namespace, dialect namespace literal, and parser/printer declarations.
