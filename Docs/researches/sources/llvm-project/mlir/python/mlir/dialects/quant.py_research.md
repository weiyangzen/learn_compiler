# Research: sources/llvm-project/mlir/python/mlir/dialects/quant.py

## Purpose
Exposes Quant dialect C-extension bindings.

## Important APIs/Data Structures
Wildcard symbols from `_mlirDialectsQuant`.

## Control Flow
Single import-time wildcard import.

## Dependencies
Compiled Quant dialect extension.

## Integration Points
Python import path for quantization dialect types/attributes/helpers.

## Risks
No local fallback if extension is missing.

## Test/Build Signals
Import and parse or construct representative quantization types/attributes.
