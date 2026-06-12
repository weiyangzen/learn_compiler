# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/metadata.py

## Purpose
This test validates OpDSL metadata declarations for implemented interfaces and generated-definition flags. It checks that structured op metadata is serialized by `dump_oplib`.

## Important APIs/data structures
The file uses `@linalg_structured_op`, `implements(ContractionOpInterface)`, `defines(Canonicalizer)`, `TensorDef`, `TypeFn.cast_signed`, and matmul-style symbolic dimensions.

## Control flow
A single `matmul` structured op is declared. The `dump_oplib` module imports this file, serializes the discovered op, and FileCheck verifies the `implements` and `defines` sections.

## Dependencies
The only source dependency is `mlir.dialects.linalg.opdsl.lang`; execution depends on `mlir.dialects.linalg.opdsl.dump_oplib`.

## Integration points
The file connects Python-level metadata helpers to the YAML-like operation library format used for named linalg op generation. It verifies the public spelling of `LinalgContractionOpInterface` and `hasCanonicalizer`.

## Risks
Interface and definition names are generated-facing strings. Renaming DSL aliases, changing serialized names, or reordering metadata can break downstream generators and this test.

## Test/build signals
The lit command is `%PYTHON -m mlir.dialects.linalg.opdsl.dump_oplib --file %s | FileCheck %s`. Passing output has `matmul`, `implements: - LinalgContractionOpInterface`, and `defines: - hasCanonicalizer`.
