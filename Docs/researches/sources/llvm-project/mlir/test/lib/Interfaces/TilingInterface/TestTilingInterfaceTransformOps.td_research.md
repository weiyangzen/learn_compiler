# Research: sources/llvm-project/mlir/test/lib/Interfaces/TilingInterface/TestTilingInterfaceTransformOps.td

## Purpose
This TableGen file declares Transform dialect test operations used to drive `TilingInterface` transformations through transform IR.

## Important APIs/Data Structures
- It includes Transform dialect base definitions, transform interfaces/types, SCF device mapping, side-effect interfaces, and op base definitions.
- Declared ops include `test.fuse_and_yield`, `test.fuse_consumer_using_slice`, `test.fuse_consumer`, `test.tile_using_forall`, `test.fuse_using_forall`, `test.tile_and_fuse_outer_parallel_partial_reduction`, `test.tile_using_custom_loop`, `test.query_producer_fusability`, and `test.query_consumer_fusability`.
- Ops use `TransformHandleTypeInterface`, array attributes for tile sizes/interchange/reduction dims, optional device mapping, transform op interfaces, memory effects, and tracking-listener failure traits.

## Control Flow
TableGen describes operands, results, traits, descriptions, and assembly formats. The generated classes delegate behavior to C++ methods implemented in `TestTilingInterfaceTransformOps.cpp`.

## Dependencies
The file depends on SCF device mapping attributes, Transform dialect definitions, transform interfaces, transform types, side-effect interfaces, and core op base TableGen definitions.

## Integration Points
CMake generates `.h.inc` and `.cpp.inc` from this file, and the C++ extension registers the resulting ops into the Transform dialect.

## Risks
Assembly formats and operand/result segment traits must stay aligned with C++ accessors. Misspelled result names or changed attribute defaults can break tests or generated APIs.

## Test/Build Signals
Signals include successful TableGen generation, transform IR parsing/printing for every declared op, and C++ compilation of generated accessors used by the implementation.
