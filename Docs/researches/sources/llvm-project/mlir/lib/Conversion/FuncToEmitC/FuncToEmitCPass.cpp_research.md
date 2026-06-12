# Research: sources/llvm-project/mlir/lib/Conversion/FuncToEmitC/FuncToEmitCPass.cpp

## Purpose
Defines the standalone pass that applies Func-to-EmitC conversion patterns.

## Important APIs/data structures
`ConvertFuncToEmitC` derives from the generated pass base. It creates a `ConversionTarget`, `RewritePatternSet`, and local `TypeConverter`.

## Control Flow
The pass marks EmitC legal and `func.call`, `func.func`, and `func.return` illegal. It creates a type converter that preserves only EmitC-supported types, populates Func-to-EmitC patterns, and applies partial conversion to the current operation.

## Dependencies
Depends on FuncToEmitC pattern API, EmitC dialect, Func dialect, Pass infrastructure, and dialect conversion.

## Integration Points
This is the direct pass alternative to the generic Convert-to-EmitC path. It shares the same pattern population function as the dialect interface implementation.

## Risks
Unsupported types or multiple-result Func constructs cause conversion failure. The target only declares EmitC legal and the specific Func operations illegal, so unrelated dialect operations may remain according to partial conversion legality.

## Test/build signals
Tests should run the pass over modules with supported functions/calls/returns, unsupported types, and multi-result functions to verify success and failure behavior.
