# Research: sources/llvm-project/mlir/lib/Conversion/ArithToEmitC/ArithToEmitCPass.cpp

## Purpose
This file implements the standalone pass that converts the Arith dialect to the EmitC dialect using the reusable patterns from `ArithToEmitC.cpp`.

## Important APIs/data structures
The pass class is `ConvertArithToEmitC`, derived from generated `ConvertArithToEmitCBase`. It uses `ConversionTarget`, `TypeConverter`, `RewritePatternSet`, `populateArithToEmitCPatterns`, and `applyPartialConversion`.

## Control Flow
The pass marks `emitc::EmitCDialect` legal and `arith::ArithDialect` illegal. It creates a type converter that preserves types supported by EmitC and rejects unsupported types. It populates Arith-to-EmitC patterns, then applies partial conversion to the current operation. Failure to legalize remaining Arith operations signals pass failure.

## Dependencies
The file depends on the Arith-to-EmitC public pattern header, Arith and EmitC dialects, pass infrastructure, dialect conversion, and generated pass definitions from `Passes.h.inc`.

## Integration Points
This is the pass-level entry point for MLIR pipelines that explicitly request conversion to EmitC. It complements the dialect interface in `ArithToEmitC.cpp`, which supports generic convert-to-EmitC flows.

## Risks
Because the whole Arith dialect is illegal, any unsupported operation or unsupported type left after pattern application fails the pass. The fallback type converter only accepts EmitC-supported types, so vector/tensor or unsupported floating/integer cases can block conversion.

## Test/build signals
Tests should check successful pass legalization for supported scalar Arith operations and pass failure for unsupported Arith operations or unsupported types. Build signals include successful generation of `GEN_PASS_DEF_CONVERTARITHTOEMITC` symbols and linkage with EmitC transforms.
