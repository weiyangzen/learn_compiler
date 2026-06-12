# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/nvvmir.ll

## Purpose

Tests LLVMIR import of NVVM intrinsics into MLIR NVVM/LLVM dialect operations.

## Important APIs and Data Structures

Uses NVVM special register reads, reciprocal approximation, barriers, warp sync, shuffle variants, vote ballot, MMA intrinsics for f16/f32/f64/int/binary forms, and generated declarations for `llvm.nvvm.*`. The important output APIs are `nvvm.read.ptx.sreg.*`, barrier/shuffle/vote/MMA MLIR ops, and LLVM dialect function declarations where needed.

## Control Flow

Functions call representative NVVM intrinsics. The importer recognizes intrinsic declarations, lowers known intrinsics to NVVM dialect ops with correct result packing, and leaves/prints declarations for intrinsic references as required.

## Dependencies

Depends on LLVM intrinsic resolution, MLIR LLVMIR importer, NVVM dialect registration, vector/struct type import, and FileCheck.

## Integration Points

Connects CUDA/NVVM LLVM IR ingestion to MLIR GPU/NVVM pipelines. It is a sentinel for keeping NVIDIA backend intrinsics importable.

## Risks

NVVM intrinsic names encode shapes, layouts, saturation, and result tuple forms; a mismatch can produce type-correct but semantically wrong MLIR. New LLVM intrinsic variants may require dialect support updates.

## Test and Build Signals

Validated by `mlir-translate -import-llvm %s | FileCheck %s`; checks cover labels and representative intrinsic op spellings.
