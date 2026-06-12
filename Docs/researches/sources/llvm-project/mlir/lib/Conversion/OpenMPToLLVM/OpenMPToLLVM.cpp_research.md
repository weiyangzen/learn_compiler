# Research: sources/llvm-project/mlir/lib/Conversion/OpenMPToLLVM/OpenMPToLLVM.cpp

## Purpose
This file converts OpenMP dialect operations so their operands, results, type attributes, and region argument types are compatible with LLVM dialect lowering. It also defines a pass that composes OpenMP conversion with arithmetic, control-flow, function, and MemRef finalization patterns.

## Important APIs/data structures
- `OpenMPOpConversion<T>` is a generic `ConvertOpToLLVMPattern` instantiated for all OpenMP operations from `OpenMPOps.cpp.inc`.
- `configureOpenMPToLLVMConversionLegality` dynamically marks OpenMP operations legal when operand/result types, regions, and type attributes are legal under the `LLVMTypeConverter`.
- `populateOpenMPToLLVMConversionPatterns` adds OpenMP type-preserving conversions and all OpenMP op patterns.
- Preserved special OpenMP types include `CanonicalLoopInfoType`, `MapBoundsType`, `AffinityEntryType`, and `IteratedType`.
- `ConvertOpenMPToLLVMPass` composes Arith, ControlFlow, Assert, MemRef, Func, and OpenMP conversion patterns.
- `OpenMPToLLVMDialectInterface` integrates the patterns with generic ConvertToLLVM flows.

## Control Flow
For each matched OpenMP op, the pattern converts result types, rewrites type attributes, forwards converted operands from the adaptor, creates a new operation of the same OpenMP op class, inlines regions into the new op, converts region types, and replaces the old op. The pass builds the full pattern set, marks a few OpenMP ops explicitly legal, configures dynamic OpenMP legality, and applies partial conversion to the module.

## Dependencies
The file depends on Arith-to-LLVM, ControlFlow-to-LLVM, ConvertToLLVM interfaces, Func-to-LLVM, LLVM common conversion target and patterns, MemRef-to-LLVM finalization, LLVM dialect, OpenMP dialect, pass support, and generated OpenMP operation lists.

## Integration Points
This conversion is a bridge for OpenMP dialect operations in an LLVM dialect module before final translation through OpenMP IRBuilder. It preserves OpenMP-specific helper types that are consumed later by translation rather than converted directly in this pass.

## Risks
Some OpenMP operations reject memref variable operands in the generic conversion path, specifically atomic update/write, flush, map bounds, and threadprivate cases. Region bodies are moved without semantic rewriting beyond type conversion, so nested illegal ops require other patterns in the composed pipeline. Preserved OpenMP helper types are intentionally not LLVM types and rely on later OpenMP translation to remove or consume them.

## Test/build signals
Tests should cover operand/result conversion, type attribute conversion, region argument conversion, preserved helper types, legal barrier/flush/taskwait/taskyield/terminator behavior, and failure for unsupported memref operands in the guarded operations. Build signals include successful generation of OpenMP op lists and linkage with the composed conversion libraries.
