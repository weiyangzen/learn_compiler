# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/LLVMIR/LLVMToLLVMIRTranslation.cpp

## Purpose

This file implements the export direction from MLIR LLVM dialect operations and attributes to LLVM IR. It supplies the dialect translation interface for instruction-level lowering, intrinsic calls, calls/invokes, control flow, inline assembly, metadata, module flags, and selected discardable attributes.

## Important APIs/data structures

The main interface is `LLVMDialectLLVMIRTranslationInterface`, a subclass of `LLVMTranslationDialectInterface`. It delegates operation lowering to `convertOperationImpl` and metadata post-processing to `amendOperationImpl`.

Important helpers include `getFastmathFlags`, `getOverloadedDeclaration`, `convertOperandBundles`, `convertCallLLVMIntrinsicOp`, `convertMetadataAttr`, `convertNamedMetadataOp`, `convertLinkerOptionsOp`, `convertModuleFlagValue`, `convertModuleFlagProfileSummaryAttr`, `convertModuleFlagsOp`, `lookupNonFunctionSymbolCallee`, and `getLocalScopeFromLoc`.

The file relies heavily on generated lowering includes: `LLVMConversionEnumsToLLVM.inc`, `LLVMConversions.inc`, and `LLVMIntrinsicConversions.inc`. Runtime state is carried through `LLVM::ModuleTranslation`, which maps MLIR values, blocks, functions, globals, aliases, ifuncs, calls, and branch operations to LLVM IR objects.

## Control Flow

`convertOperationImpl` begins by guarding the builder fast-math flags and applying MLIR fastmath attributes if present. Generated conversion includes handle many LLVM dialect operations and generated intrinsic wrappers first. Custom logic then handles operations needing special symbol, metadata, or control-flow treatment.

`LLVM::CallOp` lowering distinguishes direct calls, indirect calls, aliases, and ifunc callees. It converts operand bundles, calling convention, tail-call kind, numerous function attributes, memory effects, argument/result attributes, access group metadata, alias scope metadata, and TBAA metadata before mapping the result and call object. `CallIntrinsicOp` validates intrinsic existence, overload signatures, return type, required arguments, operand bundles, fast-math flags, and arg/result attributes.

`InlineAsmOp` builds an LLVM inline asm callee from MLIR operand/result types, dialect, constraints, side-effect/align-stack flags, tail-call kind, and optional element type operand attributes. `InvokeOp` mirrors call lowering with normal and unwind destinations. Landing pads, unconditional branches, conditional branches, switches, indirect branches, address-of, dso-local-equivalent, block addresses, and block tags receive explicit lowering paths.

Module metadata helpers translate MLIR metadata attributes to `llvm::Metadata`, populate named metadata, linker options, module flags, CG profile entries, string-array flags, and profile summary module flags. `amendOperationImpl` translates discardable `llvm.mmra` attributes back into LLVM MMRA metadata attached to generated instructions.

Registration inserts the LLVM dialect and installs this export interface on the dialect.

## Dependencies

The file depends on LLVM dialect attributes and operations, MLIR call interfaces, `LLVM::ModuleTranslation`, and LLVM IRBuilder, DIBuilder, InlineAsm, MDBuilder, MatrixBuilder, instructions, and memory model relaxation annotations. It also depends on generated conversion tables and enum conversion helpers.

## Integration Points

This is the core LLVM dialect export hook consumed by MLIR's target LLVM IR exporter. It must stay consistent with verifier rules in the LLVM dialect, the symbol table conventions for globals/functions/aliases/ifuncs, and `ModuleTranslation`'s mappings for values, blocks, metadata, and debug information.

It integrates with the import file for round-trip fidelity of operand bundles, intrinsics, MMRA metadata, module flags, branch weights, and alias analysis metadata.

## Risks

The custom call lowering has many attribute paths, so missing a newly added LLVM dialect call attribute can silently lose semantics. Intrinsic calls enforce strict signature equality, which is useful for diagnostics but means type conversion drift causes export failure. Placeholder globals for unresolved block addresses rely on later replacement. `convertMetadataAttr` returns null for unsupported nested metadata attributes, so named metadata can be partially skipped.

Generated conversions are opaque in this source and must remain synchronized with LLVM dialect op definitions. `amendOperationImpl` applies MMRA metadata to all produced instructions, which is correct for discardable attributes only if the instruction list from generic translation accurately represents the MLIR operation.

## Test/build signals

Build signals include successful compilation of generated LLVM conversion includes and linkage into `MLIRLLVMToLLVMIRTranslation`. Tests should export calls to functions, aliases, ifuncs, indirect callees, operand bundles, inline asm with element type attrs, invokes, landingpads, switches, indirect branches, block addresses before and after block tags, overloaded intrinsics, module flags, named metadata, linker options, and MMRA attributes. Round-trip tests with the import file are especially valuable.
