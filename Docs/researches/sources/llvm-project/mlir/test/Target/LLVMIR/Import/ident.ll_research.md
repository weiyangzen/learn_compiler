# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/ident.ll

## Purpose
This test checks import of LLVM `!llvm.ident` module metadata.

## Important APIs/Data Structures
It uses named metadata containing an identity string and expects a top-level module attribute `llvm.ident`.

## Control Flow
There is no executable code; FileCheck inspects module attributes after import.

## Dependencies
It depends on `mlir-translate -import-llvm -split-input-file`, FileCheck, and importer support for `!llvm.ident`.

## Integration Points
Compiler identity metadata is provenance information that should survive translation for diagnostics and round-tripping.

## Risks
The risk is silent metadata loss or failure to handle multiple/structured identity entries as LLVM evolves.

## Test/Build Signals
The FileCheck signal is `llvm.ident = "flang version 61.7.4"` in imported module attributes.
