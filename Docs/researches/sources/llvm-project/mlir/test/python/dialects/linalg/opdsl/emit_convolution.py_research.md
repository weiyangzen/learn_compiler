# Research: sources/llvm-project/mlir/test/python/dialects/linalg/opdsl/emit_convolution.py

## Purpose
This test verifies linalg OpDSL emission for a polymorphic convolution-like structured op. It checks affine indexing map generation, iterator classification, type casts, multiplication, accumulation, and result tensor type.

## Important APIs/data structures
The file uses `@linalg_structured_op`, `TensorDef`, `IndexAttrDef`, `domain`, `TypeFn.cast_signed`, type variables `TV.T1`, `TV.T2`, `U`, dimensions `D.*`, shapes `S.*`, and `func.FuncOp.from_py_func`.

## Control flow
The structured op `conv_poly` is declared first. Inside a fresh `Context`, a module is created with one Python-backed function `test_f32i32_conv`. That function calls `conv_poly` with non-default strides and default dilations. The module is printed for FileCheck.

## Dependencies
Dependencies include MLIR IR bindings, builtin/func/linalg dialects, and the linalg OpDSL language package.

## Integration points
This file validates the path from Python DSL declaration to emitted `linalg.generic` IR inside a `func.func`. It integrates index attributes with affine maps and verifies arithmetic dialect ops generated in the generic body.

## Risks
Stride/dilation symbol substitution is easy to regress because it changes affine maps. Type conversion from `f32` inputs to `i32` accumulation must select `arith.fptosi`; signedness or type-function changes would alter the body.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output contains the expected convolution maps, six iterator types, casts, `arith.muli`, `arith.addi`, and a tensor result of `tensor<1x2x4x1xi32>`.
