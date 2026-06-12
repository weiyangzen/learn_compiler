# Research: sources/llvm-project/mlir/test/CAPI/sparse_tensor.c

Purpose
This file tests round-tripping of `#sparse_tensor.encoding` attributes through the sparse tensor dialect C API.

Important APIs/data structures
Key APIs are `mlirAttributeParseGet`, `mlirAttributeIsASparseTensorEncodingAttr`, `mlirSparseTensorEncodingAttrGetDimToLvl`, `mlirSparseTensorEncodingAttrGetLvlToDim`, `mlirSparseTensorEncodingGetLvlRank`, level type accessors, position/coordinate bitwidth accessors, explicit/implicit value accessors, and `mlirSparseTensorEncodingAttrGet`.

Control flow
`main` registers the sparse tensor dialect, then `testRoundtripEncoding` parses an encoding with dense and compressed levels, extracts every field, rebuilds a new attribute from those fields, and compares equality.

Dependencies
It depends on sparse tensor C APIs, core IR APIs, and standard C allocation for the level type array.

Integration points
The test provides C API coverage for the same encoding objects used by sparse tensor lowering and Python integration tests.

Risks
Level type numeric values are checked directly, so enum encoding changes will affect this test even if semantic printing remains stable.

Test/build signals
`mlir-capi-sparse-tensor-test` must print expected affine maps, level types, bitwidths, explicit/implicit values, and `equal: 1`.
