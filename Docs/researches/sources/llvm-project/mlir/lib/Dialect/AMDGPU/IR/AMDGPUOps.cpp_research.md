# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/IR/AMDGPUOps.cpp

## Purpose
Implements AMDGPU dialect operation verifiers, canonicalization patterns, folding hooks, and assembly helpers.

## Important APIs/data structures
Important routines include verifiers for packed fp8/scaled truncation, raw buffer ops, WMMA/MFMA/sparse matrix ops, DPP, LDS/DMA/barrier/prefetch ops, `FatRawBufferCastOp` type inference and dimension reification, `parseMNKDimensionList`, descriptor folding, and canonicalization patterns such as out-of-bounds raw-buffer elimination, LDS barrier removal, memory counter wait fusion, gather cast folding, async load mask folding, and scaled-MFMA scale packing.

## Control Flow
Most control flow is verifier-driven: each operation checks operand types, vector lengths, matrix dimensions, memory spaces, index counts, transfer widths, and ISA-specific attribute combinations. Canonicalization patterns match narrow structural cases and either erase, fold operands, replace with constants, or update operation attributes in place. Generated operation classes are included at the end.

## Dependencies
Depends on AMDGPU memory-space utilities, Arith, GPU, ROCDL, MemRef and MemRef utilities, vector ops, indexing utilities, MLIR builders/diagnostics/pattern matching, and generated AMDGPU op classes.

## Integration Points
Provides runtime semantics for TableGen-declared AMDGPU ops used by parsers, verifiers, canonicalizers, and lowerings. Memory-space checks align with AMDGPU address-space attributes and downstream ROCDL expectations.

## Risks
Verifier rules encode hardware- and ISA-specific constraints; incorrect dimensions or type combinations can admit invalid code or reject valid code. Canonicalizers for out-of-bounds buffer accesses rely on static layout and constant indices. Several comments indicate chipset gating is enforced elsewhere, so this file is not the only source of legality.

## Test/build signals
Build depends on generated AMDGPU op includes. Tests should cover positive and negative verifier cases, canonicalization of raw buffer OOB accesses, descriptor folding, scaled-MFMA packing, memory counter wait fusion, and parser/printer behavior for MNK dimension lists.
