# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/arguments.py

## Purpose
This file tests how the linalg OpDSL captures operation argument metadata when dumping an op library. It focuses on tensor, scalar, function-attribute, and index-attribute argument definitions.

## Important APIs/data structures
The source uses `@linalg_structured_op`, `TensorDef`, `ScalarDef`, `BinaryFnAttrDef`, `UnaryFnAttrDef`, `TypeFnAttrDef`, `IndexAttrDef`, symbolic shapes `S.*`, dimensions `D.*`, type variables `T`/`U`, and function enums such as `BinaryFn.mul`.

## Control flow
The module defines three structured ops: `matmul`, `fill`, and `strided_copy`. The lit command invokes `mlir.dialects.linalg.opdsl.dump_oplib --file %s`, which imports the file, discovers decorated ops, and prints YAML-like metadata checked by FileCheck.

## Dependencies
The only code dependency is `mlir.dialects.linalg.opdsl.lang`. The test driver depends on the `dump_oplib` module and FileCheck.

## Integration points
It connects Python DSL declarations to serialized operation library metadata consumed by linalg named-op generation. It specifically validates shape maps, argument kinds, default function attributes, index-attribute maps, and default index values.

## Risks
Metadata field ordering and naming are part of the expected output. Changes in default enum spelling, shape-symbol ordering, or scalar argument representation would break the check.

## Test/build signals
The lit command is `%PYTHON -m mlir.dialects.linalg.opdsl.dump_oplib --file %s | FileCheck %s`. Passing output contains one `---` section per structured op with expected `args` entries.
