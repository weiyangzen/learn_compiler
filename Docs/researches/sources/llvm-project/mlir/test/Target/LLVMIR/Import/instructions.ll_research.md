# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/instructions.ll

## Purpose
This comprehensive test validates import of many LLVM instructions into MLIR LLVM dialect operations.

## Important APIs/Data Structures
It covers integer and floating arithmetic, comparisons, casts, vector extract/insert/shuffle, aggregate insert/extract, select, alloca, load/store metadata, invariant groups, atomics, cmpxchg, direct/indirect/vararg calls, inline asm, GEPs with static and dynamic indices and nowrap flags, call attributes, freeze, unreachable, fence, invoke-like EH pieces, and incompatible call/callee type handling.

## Control Flow
The file is split into many small functions, each isolating one instruction family. Most are straight-line; some include call/control-flow or EH-sensitive cases.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and broad LLVM dialect instruction coverage.

## Integration Points
This is a central importer coverage file. It verifies instruction conversion in the context of function signatures, symbol lookup, memory operations, atomics, inline assembly, and type conversion.

## Risks
The risk surface is broad: operand order, attribute placement, atomic ordering/syncscope, vararg signatures, inline asm constraints, GEP index typing, and metadata preservation can regress independently.

## Test/Build Signals
Passing FileCheck across all labels indicates that the importer handles the covered instruction families and their attributes with expected MLIR spelling.
