# Research: sources/llvm-project/mlir/lib/Conversion/SCFToSPIRV/SCFToSPIRV.cpp

## Purpose
This file defines rewrite patterns that lower SCF control-flow operations to structured SPIR-V control flow. It handles `scf.for`, `scf.if`, `scf.while`, and `scf.yield`, using SPIR-V loop, selection, branch, load, store, and function-scope variable operations.

## Important APIs/data structures
`ScfToSPIRVContextImpl` maps each generated `spirv::LoopOp` or `spirv::SelectionOp` to result-storage `spirv::VariableOp`s. `SCFToSPIRVPattern` is the common base and keeps a `SPIRVTypeConverter` reference. Key patterns are `ForOpConversion`, `IfOpConversion`, `WhileOpConversion`, and `TerminatorOpConversion`.

## Control Flow
`scf.for` becomes a `spirv::LoopOp` with entry, header, continue, and merge blocks. Loop-carried values become header block arguments and output variables loaded after the loop. `scf.if` becomes `spirv::SelectionOp` with explicit selection header and merge blocks. `scf.while` moves the before and after regions into a `spirv::LoopOp`, rewrites `scf.condition` to conditional branch, and rewrites the after-region yield to branch back to the header. `scf.yield` stores yielded values into parent output variables and, for loops, updates backedge branch operands.

## Dependencies
The file depends on SCF, SPIR-V ops, SPIR-V target/ABI attributes, SPIR-V conversion infrastructure, dialect conversion, and LLVM formatting utilities.

## Integration Points
`populateSCFToSPIRVPatterns` exposes the conversion patterns to `SCFToSPIRVPass.cpp` and any other progressive conversion pipeline using `SPIRVTypeConverter`.

## Risks
The implementation deliberately bypasses some conversion-framework type automation for SCF-carried values. Result passing relies on temporary SPIR-V function variables because structured SPIR-V regions do not directly yield values. Unsupported SCF parents for `scf.yield` fail. Incorrect context bookkeeping can misroute yielded values.

## Test/build signals
Tests should cover signed and unsigned `scf.for`, loop-carried values, `if` with and without else regions, result-producing `while`, type-conversion failures, and nested yields. Build requires the SPIR-V dialect and conversion utilities.
