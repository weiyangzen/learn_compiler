# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/debug-info.ll

## Purpose
This large test verifies LLVM debug metadata import into MLIR location and `#llvm.di_*` attributes.

## Important APIs/Data Structures
It covers unknown/module/instruction locations, subprograms, compile units, files, lexical blocks, inlined-at chains, local variables, derived and composite types, subroutine types, global variables, module flags, debug intrinsics, and assorted DI flags/encodings.

## Control Flow
Most functions have simple arithmetic or calls annotated with debug locations. The test is organized into split sections so FileCheck can inspect printed debug metadata and operation locations independently.

## Dependencies
It depends on `mlir-translate -import-llvm -mlir-print-debuginfo -split-input-file`, FileCheck, LLVM debug metadata parsing, and MLIR LLVM dialect debug attribute printers.

## Integration Points
Debug-info import ties LLVM IR source locations and debug metadata to MLIR operations, globals, and functions. This is central for imported IR diagnostics, debugging, and round-trip fidelity.

## Risks
The risk surface is broad: distinct metadata identity, recursive type graphs, lexical scope nesting, inlined locations, and optional DI fields can all regress independently. Printer formatting changes may also affect FileCheck expectations.

## Test/Build Signals
The primary signal is stable FileCheck output with `-mlir-print-debuginfo`, including expected `loc(...)` aliases and `#llvm.di_*` attributes.
