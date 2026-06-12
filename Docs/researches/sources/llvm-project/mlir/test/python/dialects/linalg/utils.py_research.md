# Research: sources/llvm-project/mlir/test/python/dialects/linalg/utils.py

## Purpose
This file tests linalg utility functions that classify operations and infer indexing dimensions. It covers contractions, convolutions, indexing-map extraction, and map-only dimension inference.

## Important APIs/data structures
Important APIs include `linalg.isa_contraction_op`, `linalg.infer_contraction_dimensions`, `linalg.isa_convolution_op`, `linalg.infer_convolution_dimensions`, `linalg.get_indexing_maps`, `linalg.infer_contraction_dimensions_from_maps`, `linalg.fill`, `linalg.contract`, and `linalg.conv_2d_nhwc_hwcf`.

## Control flow
Each decorated test builds a module in a fresh context, defines functions with static and dynamic tensor shapes, creates fill/contraction/convolution ops, and asserts inferred dimension groups. Some tests operate directly on `AffineMap` lists without creating linalg ops.

## Dependencies
The file depends on arith, func, linalg, linalg OpDSL imports, and core MLIR IR types/maps.

## Integration points
It connects Python operation wrappers to C++/binding utility logic that identifies linalg structured operation semantics. It verifies dimension records such as `m`, `n`, `k`, `batch`, `output_image`, `filter_loop`, strides, and dilations.

## Risks
The utility functions encode semantic conventions for map interpretation. Reordering maps, changing default convolution strides/dilations, or altering how elementwise maps are classified can break assertions even if printed IR is unchanged.

## Test/build signals
The lit command is `%PYTHON %s` without FileCheck. Success is assertion-only: the process exits 0 after all inferred dimensions and map lists match expectations.
