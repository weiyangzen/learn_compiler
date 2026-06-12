# Research: sources/llvm-project/mlir/lib/Conversion/FuncToLLVM/FuncToLLVM.cpp

## Purpose
This file implements Func dialect to LLVM dialect conversion, including `func.func`, `func.call`, `func.call_indirect`, `func.constant`, `func.return`, and cleanup of compatible `unrealized_conversion_cast` operations. It also defines the `convert-func-to-llvm` pass and a small pass that sets the LLVM module data layout string.

## Important APIs/data structures
The central exported helper is `mlir::convertFuncOpToLLVMFuncOp`, which converts any `FunctionOpInterface` with a builtin `FunctionType` into `LLVM::LLVMFuncOp`. Pattern population APIs are `populateFuncToLLVMFuncOpConversionPattern` and `populateFuncToLLVMConversionPatterns`. Important local helpers include `convertFuncSignature`, `createLLVMFuncOp`, `propagateFunctionArgResAttrs`, `wrapWithCInterface`, and `restoreByValRefArgumentType`.

Key attributes handled here are `func.varargs`, `llvm.linkage`, `llvm.bareptr`, `llvm.emit_c_interface`, `llvm.readnone`, and LLVM argument attributes such as byval, byref, sret, and inalloca. The implementation relies on `LLVMTypeConverter`, `TypeConverter::SignatureConversion`, `LoweredLLVMFuncAttrs`, `MemRefDescriptor`, `UnrankedMemRefDescriptor`, and `SymbolTableCollection`.

## Control flow
Function conversion validates that the original function type is `FunctionType`, decides whether bare pointer calling convention applies from the op attribute or converter option, converts the signature, rejects unsupported C wrappers for variadic functions, lowers discardable function attributes, creates `LLVM::LLVMFuncOp`, propagates argument/result attributes, moves the region, applies entry block signature conversion, restores byval/byref argument value types through loads, optionally emits a C interface wrapper, and returns the new op.

Call lowering packs multi-result calls into an LLVM struct result, promotes operands according to memref calling convention, creates `LLVM::CallOp`, extracts packed results, reconstructs memref descriptors for bare pointer results, copies unranked memref descriptors when needed, and replaces the original call with grouped replacement values. Return lowering mirrors that convention by converting memref returns, copying unranked descriptors, and packing multiple return operands into an LLVM struct with `llvm.poison` plus `llvm.insertvalue`.

The pass builds `LowerToLLVMOptions` from data layout analysis and pass options, populates Func conversion patterns, and runs `applyPartialConversion` with `LLVMConversionTarget`.

## Dependencies
The file depends on Arith, ControlFlow, Func, LLVM, LLVMCommon, ConvertToLLVM interfaces, data layout analysis, symbol tables, and dialect conversion. It also uses `lowerDiscardableAttrsForLLVMFunc` to share function attribute lowering with other LLVM paths.

## Integration points
`FuncToLLVMDialectInterface` registers Func as a provider of ConvertToLLVM patterns, allowing aggregate LLVM conversion passes to discover these patterns without directly invoking this pass. GPU device lowering reuses the C wrapper attribute behavior by tagging `func.func` operations before generic conversion. The C wrapper helpers create `_mlir_ciface_*` symbols that external C callers can use with pointer-to-memref-descriptor ABI.

## Risks
The C wrapper path rejects variadic functions unless bare pointer calling convention is active. Attribute propagation is conservative for arguments expanded into multiple LLVM arguments, so unsupported attributes are replaced with empty dictionaries. Bare pointer calling convention does not support unranked memrefs in call/return paths. Symbol table updates must be synchronized with `SymbolTableCollection`; stale symbol tables would break callee lookup and replacement.

## Test/build signals
Build coverage comes from the conversion pass target that compiles this implementation and its generated pass declarations. Behavioral signals should include tests for ordinary function/call/return lowering, bare pointer ABI, C wrapper generation for internal and external functions, varargs rejection, byval/byref load restoration, multi-result struct packing, unranked memref descriptor copying, and preservation/conversion of LLVM function and argument attributes.
