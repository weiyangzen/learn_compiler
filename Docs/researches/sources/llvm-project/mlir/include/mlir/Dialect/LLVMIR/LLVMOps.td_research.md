# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMOps.td

## Purpose
This TableGen file defines the core MLIR LLVM dialect operations that model LLVM IR instructions and the auxiliary MLIR operations needed to represent LLVM modules. It covers arithmetic, comparisons, memory operations, casts, calls, vectors, aggregate insert/extract, terminators, globals, aliases, functions, constants, atomics, inline assembly, intrinsic calls by name, linker options, module flags, and named metadata.

## Important APIs/Data Structures
Reusable operation classes include `LLVM_Builder`, `LLVM_TerminatorOp`, arithmetic bases, comparison bases, cast bases, and memory access bases inherited from `LLVMOpBase.td`. Important concrete ops include `LLVM_AllocaOp`, `LLVM_GEPOp`, `LLVM_LoadOp`, `LLVM_StoreOp`, `LLVM_InvokeOp`, `LLVM_CallOp`, `LLVM_ReturnOp`, `LLVM_SwitchOp`, `LLVM_GlobalOp`, `LLVM_AliasOp`, `LLVM_IFuncOp`, `LLVM_LLVMFuncOp`, `LLVM_ConstantOp`, `LLVM_AtomicRMWOp`, `LLVM_AtomicCmpXchgOp`, `LLVM_FenceOp`, `LLVM_InlineAsmOp`, `LLVM_CallIntrinsicOp`, `LLVM_ModuleFlagsOp`, and `LLVM_NamedMetadataOp`.

The file uses many attribute/data structures: integer overflow flags, exact/disjoint/non-negative flags, fastmath flags, GEP no-wrap flags, atomic ordering/binop enums, linkage, visibility, calling convention, tail call kind, loop annotations, branch weights, comdat references, debug expressions, memory effects, target feature attributes, function/global passthrough attributes, op bundles, arg/result attribute arrays, and metadata node arrays.

## Control Flow
The file is organized by LLVM IR feature area. Arithmetic and casts share template classes with embedded LLVM IRBuilder calls and MLIR import builders. Memory ops construct LLVM loads/stores/allocas/GEPs and attach optional metadata using patterns from `LLVMOpBase.td`. Calls and invokes model direct and indirect callees, optional variadic callee types, operand bundles, branch destinations, and argument/result attributes. Terminators model CFG successors and branch operands. Top-level auxiliary ops model symbols and initializer regions rather than single LLVM instructions.

Generated control flow is driven by declarative traits, custom assembly formats, verifiers, folders, canonicalizers, region verifiers, and embedded import/export snippets. Some ops have custom class declarations that expose convenience methods such as `getCalleeFunctionType`, `getInitializerRegion`, `getAddrSpace`, `getCaseOperands`, `getFunction`, and `addEntryBlock`.

## Dependencies
The file includes LLVM dialect attributes/enums/base definitions and MLIR interfaces for functions, symbols, calls, control flow, inferred types, memory slots, side effects, and view-like operations. It depends on type constraints and memory metadata snippets from `LLVMOpBase.td`. Embedded snippets reference LLVM IRBuilder methods, LLVM instruction classes, module import/export helpers, predicate conversion helpers, atomic conversion helpers, metadata conversion helpers, symbol-table utilities, and dialect type helpers.

## Integration Points
This file is the central operation contract for the LLVM dialect. It integrates with MLIR parsing/printing, verification, folding, canonicalization, memory promotion/destructuring, call graph and symbol analysis, CFG interfaces, LLVM IR import/export, module-level metadata conversion, and target-specific function/global attributes. `LLVM_LLVMFuncOp`, `LLVM_GlobalOp`, `LLVM_AliasOp`, `LLVM_IFuncOp`, comdat ops, and metadata ops define the module-level representation used by LLVM lowering and round-trip pipelines.

## Risks
The broadest risk is semantic mismatch with LLVM IR. Call/invoke signatures must distinguish direct, indirect, variadic, zero-result, and one-result functions exactly. Memory and atomic ops require correct alignment, ordering, syncscope, volatility, alias metadata, and loadable-type checks. GEP constant/dynamic index modeling and no-wrap flags are fragile because they encode low-level pointer arithmetic semantics. Global, alias, and function operations have complex symbol and region invariants. Inline assembly explicitly forbids symbol/global references in the embedded asm string; verifier coverage is essential.

## Test/Build Signals
TableGen generation should catch invalid traits, builders, and assembly formats. Parser/printer tests should cover custom syntax for arithmetic flags, GEP indices, loads/stores, calls, invokes, switches, globals, aliases, functions, atomics, inline asm, metadata, and constants. LLVM import/export tests should verify every `llvmBuilder`/`mlirBuilder` path, especially calls, invokes, atomics, metadata, global initializers, comdats, and named metadata. Verifier tests should cover invalid function result counts, bad global initializers, bad alignments/orderings, invalid GEP indices, mismatched vector/aggregate element types, and invalid symbol references.
