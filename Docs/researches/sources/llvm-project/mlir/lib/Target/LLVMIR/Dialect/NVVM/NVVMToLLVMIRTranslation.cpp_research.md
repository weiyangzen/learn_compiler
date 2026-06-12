# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/NVVM/NVVMToLLVMIRTranslation.cpp

## Purpose

This file implements MLIR NVVM dialect export to LLVM IR. It maps NVVM dialect operations to NVPTX/NVVM LLVM intrinsics and attaches NVVM-specific function, parameter, and global annotations during LLVM IR generation.

## Important APIs/data structures

The main interface is `NVVMDialectLLVMIRTranslationInterface`, a subclass of `LLVMTranslationDialectInterface`. It implements `convertOperation`, `amendOperation`, and `convertParameterAttr`.

The file provides many intrinsic ID selection helpers: reductions, shuffles, match/vote sync, load/store matrix, bulk stores, memory barriers, proxy fences, tcgen05 load/store shapes, fence sync restrict, and scalarized intrinsic creation. `NVVM::AddFOp::lowerAddFToLLVMIR` and `NVVM::FmaOp::lowerFmaToLLVMIR` contain hand-written floating-point lowering logic for rounding, saturation, FTZ, ReLU, OOB, scalar, and vector forms.

Generated operation lowering is included through `NVVMConversions.inc`. Attribute emission uses `llvm::NVVMAttr` names and `nvvm.annotations` named metadata.

## Control Flow

`convertOperation` first verifies that the LLVM IR builder has an active insertion block, because NVVM ops are instruction-level. It then includes generated conversions, which call the helper functions in this file as needed. If no conversion matches, it returns failure.

Floating add lowering chooses between plain LLVM `fadd` and NVVM intrinsics depending on scalar type, vector type, saturation, rounding mode, and FTZ. FMA lowering similarly indexes static intrinsic tables for f16, bf16, f32, and f64 variants, including ReLU and OOB cases. `createScalarizedIntrinsicCall` handles f32/f64 vectors by extracting elements, calling a scalar intrinsic per lane, and rebuilding a vector.

`amendOperation` handles two categories. For `LLVM::GlobalOp` with the NVVM managed attribute, it adds an `nvvm.annotations` metadata tuple marking the LLVM global as managed. For `LLVMFuncOp`, it maps NVVM attributes such as maxntid, reqntid, cluster dim, max cluster rank, min CTA per SM, max registers, kernel function, and blocks-are-clusters to LLVM function attributes or PTX kernel calling convention.

`convertParameterAttr` maps the NVVM grid constant parameter attribute to an LLVM parameter attribute.

Registration inserts the NVVM dialect and attaches the export interface.

## Dependencies

The file depends on the NVVM dialect, LLVM dialect operations, `ModuleTranslation`, `IRBuilder`, `IntrinsicsNVPTX`, LLVM string/format helpers, iterator utilities, and `llvm/Support/NVVMAttributes.h`. The CMake target also depends on generated NVVM conversion include generation.

## Integration Points

This file is the NVVM dialect's LLVM IR export extension. It integrates with generic `ModuleTranslation` for type conversion, value lookup, result mapping, global/function lookup, and parameter attribute conversion. It also integrates with LLVM's NVPTX backend through exact intrinsic IDs, function attributes, PTX kernel calling convention, and `nvvm.annotations` metadata.

It pairs with `LLVMIRToNVVMTranslation.cpp` for importing supported NVVM intrinsics back into dialect ops.

## Risks

Many helper functions use `llvm_unreachable` for unsupported enum combinations, relying on MLIR verifiers and generated conversions to prevent invalid shapes, counts, layouts, scopes, and proxy combinations. The tcgen05 helpers use `std::log2(num)` as an array index, so non-power-of-two or out-of-range `num` values would be unsafe if verifier guarantees fail.

Intrinsic table indexing for floating-point variants is compact and sensitive to enum numeric ordering. Scalarization currently assumes two-lane vectors for f32/f64 vector paths. Attribute amendment has limited type checking for some integer attributes after name matching. The active-insertion-point diagnostic prevents a null dereference for misplaced ops but still leaves correctness to higher-level placement rules.

## Test/build signals

Tests should cover generated NVVM op lowering, reduction/shuffle/match/vote variants, ldmatrix/stmatrix shapes, tcgen05 shapes and counts, fences/barriers, add/fma combinations for f16, bf16, f32, f64, scalar and vector cases, managed globals, kernel functions, launch bounds attributes, cluster attributes, and grid-constant parameters. Build signals include successful generation of `NVVMConversions.inc` and availability of LLVM NVPTX intrinsic IDs referenced here.
