# Research: sources/llvm-project/mlir/lib/Conversion/SPIRVToLLVM/SPIRVToLLVM.cpp

## Purpose
This file provides the core conversion patterns and type conversions for lowering MLIR SPIR-V dialect operations, types, modules, globals, functions, control flow, memory ops, constants, and selected builtins to LLVM dialect.

## Important APIs/data structures
Public entry points are `populateSPIRVToLLVMTypeConversion`, `populateSPIRVToLLVMConversionPatterns`, `populateSPIRVToLLVMFunctionConversionPatterns`, `populateSPIRVToLLVMModuleConversionPatterns`, and `encodeBindAttribute`. Internally it defines many `SPIRVToLLVMConversion` patterns, including `AccessChainPattern`, `GlobalVariablePattern`, `FuncConversionPattern`, `ModuleConversionPattern`, `LoopPattern`, `SelectionPattern`, `LoadStorePattern`, `GroupReducePattern`, and direct conversion templates.

## Control Flow
Type conversion maps SPIR-V arrays, runtime arrays, pointers, and structs to LLVM types, using layout restrictions and client-specific address-space conversion. Pattern population registers arithmetic, bitwise, cast, comparison, constant, control-flow, GLSL, logical, memory, composite, vector shuffle, shift, return, barrier, group reduction, global, function, and module conversions. Pre-conversion `encodeBindAttribute` rewrites descriptor-set and binding attributes into stable symbol names before global lowering.

## Dependencies
The implementation depends on LLVM common type conversion, SPIR-V attribute conversion, SPIR-V ops/enums/layout utilities, LLVM dialect ops, builtin modules, pattern rewriting, dialect conversion, and LLVM type switches/formatting.

## Integration Points
`SPIRVToLLVMPass.cpp` calls the type conversion and pattern population APIs. Host launch lowering also reuses SPIR-V type conversion for global variable types. The output is LLVM dialect suitable for later LLVM IR translation.

## Risks
The lowering is broad but not complete: struct member decorations, non-natural array/runtime-array strides, unsupported storage-class mappings, and some initializer cases fail. The viewed source contains a duplicated `auto elementType = getTypeConverter()->convertType(` line in `AccessChainPattern`, which is a build risk in this checkout. Some conversions intentionally erase SPIR-V metadata or approximate builtin behavior through runtime calls/globals.

## Test/build signals
Tests should cover type conversions, descriptor/binding encoding, access chains, globals, loops/selections, branches, constants, function/module conversion, barriers, group reductions, and unsupported layouts. Compilation is a key signal because template-heavy pattern registration catches many signature mismatches.
