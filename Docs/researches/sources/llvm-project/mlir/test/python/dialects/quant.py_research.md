# Research: sources/llvm-project/mlir/test/python/dialects/quant.py

## Purpose
This file tests quant dialect type wrappers, hierarchy checks, construction APIs, property accessors, parsing equivalence, and NumPy-backed sub-channel scale/zero-point attributes.

## Important APIs/data structures
Key APIs are `quant.QuantizedType`, `AnyQuantizedType`, `UniformQuantizedType`, `UniformQuantizedPerAxisType`, `UniformQuantizedSubChannelType`, `CalibratedQuantizedType`, `default_minimum_for_integer`, `default_maximum_for_integer`, `cast_to_storage_type`, and `DenseElementsAttr.get`.

## Control flow
The hierarchy test parses several quantized type forms and asserts wrapper classes. Subsequent tests construct each type kind, print/access fields such as flags, storage/expressed types, scales, zero points, quantized dimensions, block sizes, min/max, and compare constructed types with parsed textual forms.

## Dependencies
Dependencies are NumPy, core MLIR IR, and the quant dialect Python package.

## Integration points
It verifies that quant dialect type wrappers expose C++ type properties correctly in Python and that NumPy arrays can feed dense element attributes for sub-channel quantization metadata.

## Risks
Floating-point formatting and NumPy dtype/shape conversion are common fragile points. Type hierarchy registration must keep specialized quant types distinct from base wrappers.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes printed flags/scales/zero points/dimensions/min/max and exact quant type textual forms.
