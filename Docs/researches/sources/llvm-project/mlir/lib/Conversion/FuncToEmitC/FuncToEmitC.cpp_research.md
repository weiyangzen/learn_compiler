# Research: sources/llvm-project/mlir/lib/Conversion/FuncToEmitC/FuncToEmitC.cpp

## Purpose
Implements Func dialect to EmitC conversion patterns and registers the Func dialect interface for the generic Convert-to-EmitC pass.

## Important APIs/data structures
`FuncToEmitCDialectInterface` implements `ConvertToEmitCPatternInterface`. Conversion patterns include `CallOpConversion`, `FuncOpConversion`, and `ReturnOpConversion`. The exported API is `populateFuncToEmitCPatterns`.

## Control Flow
`func.call` becomes `emitc.call` only for zero or one result. `func.func` converts argument and optional result types with the provided type converter, creates `emitc.func`, copies non-name/non-type attributes, maps declaration-only functions to `extern`, maps private definitions to `static`, inlines the body, and converts region types. `func.return` becomes `emitc.return` with zero or one operand.

## Dependencies
Uses ConvertToEmitC interfaces, EmitC dialect, Func dialect, SymbolTable utilities, TypeConverter, and dialect conversion.

## Integration Points
The direct pass and generic Convert-to-EmitC pass both reuse `populateFuncToEmitCPatterns`. Interface registration attaches the converter to `func::FuncDialect`.

## Risks
Functions and calls with multiple results are intentionally unsupported. Attribute copying excludes only symbol and type attributes, so other attributes must be valid on EmitC functions. The conversion depends on the caller-provided type converter accepting all function signature types.

## Test/build signals
Tests should cover declarations, private definitions, public functions, region type conversion, calls with zero/one result, rejection of multi-result calls/functions, and return operand limits.
