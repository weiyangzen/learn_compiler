# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgStructuredOps.td

## Purpose
This TableGen file defines the core structured operations in the MLIR Linalg dialect. It covers generic structured computation, category-level ops such as `linalg.map`, `linalg.reduce`, `linalg.transpose`, `linalg.broadcast`, `linalg.elementwise`, and contraction-family ops including `linalg.matmul`, `linalg.contract`, `linalg.batch_matmul`, and `linalg.batch_reduce_matmul`. It also includes the generated named structured op definitions from `LinalgNamedStructuredOps.yamlgen.td`.

## Important APIs/Data Structures
The central base is `LinalgStructuredBase_Op`, which gives all derived ops a single-block `linalg.yield` terminator, memory effect interfaces, `DestinationStyleOpInterface`, `LinalgStructuredInterface`, and `ReifyRankedShapedTypeOpInterface`. It adds common helpers such as `hasIndexSemantics()` and `reifyResultShapes`.

The file defines `TensorOrMemref` for operands accepted by category ops, and each op declares builder signatures, custom assembly flags, verifiers, canonicalizers/folders where applicable, `getIteratorTypesArray`, `getIndexingMaps`, `getRegionBuilder`, and destination-style mutable init accessors. Contraction-like ops expose default indexing map helpers, user-defined map detection, broadcast map validation, region builders, cast attributes, and `LinalgContractionOpInterface`.

## Control Flow
TableGen expands these definitions into C++ op declarations and definitions. At runtime, builders populate operands, results, attributes, and regions; verifiers check structural invariants; lowering and transform code consume the `LinalgStructuredInterface` methods to understand iteration domains, indexing maps, destination operands, and region semantics.

`linalg.generic` is the most general form and can represent computations through explicit maps, iterator types, and body regions. Category and contraction ops provide more constrained front doors with derived/default maps and generated regions. Named structured ops are added at the end through the YAML-generated include.

## Dependencies
This file includes Linalg base and interface TableGen files, destination-style, infer-type, side-effect, and op assembly interfaces. The generated named ops depend on `LinalgNamedStructuredOps.yamlgen.td`. Runtime implementations are expected in the corresponding Linalg dialect C++ sources that define builders, verifiers, folders, canonicalizers, and region builders declared here.

## Integration Points
The definitions feed Linalg dialect registration, parser/printer generation, transform dialect matching, tiling/vectorization/bufferization interfaces, and conversion passes. `DestinationStyleOpInterface` connects these ops to bufferization and DPS rewrites. `LinalgStructuredInterface` is the primary contract used by transformations such as generalization, specialization, tiling, fusion, packing, padding, and vectorization.

## Risks
The file is a high-blast-radius dialect contract: changing operands, attributes, result types, or custom assembly affects parser compatibility, generated C++ APIs, downstream transforms, and tests. Dynamic/user-defined indexing maps in contraction ops require careful verifier coverage because they affect iterator inference and correctness. Region builders must stay consistent with operand ordering and cast semantics, especially for matmul and contraction variants. Category ops that appear simpler than `linalg.generic` still participate in the same structured interfaces, so missing interface methods can break generic transforms.

## Test/Build Signals
The main build signal is successful TableGen generation and compilation of the Linalg dialect. Useful tests include MLIR parser/printer round trips for each op form, verifier diagnostics for invalid maps/dimensions, canonicalization/folding tests, named-to-generic and generic-to-category morph tests, and transform/lowering tests that consume the structured interface.
