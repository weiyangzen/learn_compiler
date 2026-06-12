# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/IR/VectorOps.td

## Purpose
`VectorOps.td` defines the Vector dialect operation set in TableGen. It specifies operation operands/results, traits, interfaces, builders, assembly formats, verifier/folder/canonicalizer hooks, and operation documentation.

## Important APIs/Data Structures
The file defines vector type constraints such as `AnyVectorOfNonI0Elem` and `AnyVectorOfNonZeroRankNonI0Elem`. Major operation groups are contraction/reduction (`vector.contract`, `vector.reduction`, `vector.multi_reduction`, `vector.outerproduct`, `vector.scan`), shape/data movement (`broadcast`, `shuffle`, `interleave`, `deinterleave`, `extract`, `insert`, scalable extract/insert, strided slice ops, `shape_cast`, `bitcast`, `type_cast`, `transpose`), memory/transfer (`transfer_read`, `transfer_write`, `load`, `store`, masked load/store, gather/scatter, expandload/compressstore), masks (`constant_mask`, `create_mask`, `mask`, `yield`), debugging (`print`), scalable support (`vscale`), and index generation (`step`).

Important interfaces include `MaskableOpInterface`, `MaskingOpInterface`, `VectorUnrollOpInterface`, `VectorTransferOpInterface`, `MemoryEffectsOpInterface`, `ConditionallySpeculatable`, `MemorySpaceCastConsumerOpInterface`, `AlignmentAttrOpInterface`, `DestinationStyleOpInterface`, `IndexingMapOpInterface`, `InferTypeOpInterface`, `InferIntRangeInterface`, and `ViewLikeOpInterface`.

## Control Flow
TableGen consumes each operation definition and emits C++ op classes, builders, parser/printer hooks, verifiers, folders, and canonicalizer declarations where requested. At runtime, control flow is operation-specific: e.g. `vector.mask` owns a single-block region terminated by `vector.yield`; transfer ops model memory reads/writes with optional masks and in-bounds attributes; reductions and contractions use combining-kind and iterator/indexing-map attributes to define semantics.

## Dependencies
The file includes arith bases and interfaces, Vector masking interfaces, Vector dialect and attributes, alignment/control-flow/destination-style/indexing/infer/memory/side-effect/vector/view interfaces, builtin attributes, and enum attributes. It relies on generated Vector attributes from `VectorAttributes.td`.

## Integration Points
Generated declarations are included by `VectorOps.h`; implementations in Vector IR source files provide verifiers, folders, builders, and canonicalizers. Transform and conversion passes match these ops and populate lowerings based on declared interfaces and traits.

## Risks
The operation set encodes significant semantic contracts: transfer maps and masks must match vector shapes; scalable operations cannot always be fully verified at compile time; out-of-bounds behavior differs between transfer, load/store, and masked memory ops; poison indices are allowed only where documented. Interface declarations must stay synchronized with implementations, or generated classes will compile but runtime behavior may be incomplete.

## Test/Build Signals
The key build signal is successful generation of `VectorOps.h.inc` and `VectorOps.cpp.inc`. Parser/printer, verifier, folding, canonicalization, and lowering tests for all `vector.*` operations are the main behavioral signals. Documentation generation also verifies that TableGen descriptions remain valid.
