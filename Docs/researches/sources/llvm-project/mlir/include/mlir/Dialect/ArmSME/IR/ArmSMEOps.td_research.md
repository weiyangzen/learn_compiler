# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSMEOps.td

## Purpose
This TableGen file defines the high-level ArmSME dialect operations, tile interfaces, tile/vector type constraints, enum attributes, and operation-specific assembly formats and verifiers.

## Important APIs/Data Structures
It defines `ArmSMETileType`, `ArmSMETileOpInterface`, `SMETileType`, `SMETile`, mask constraints, `TileSliceLayout`, `CombiningKind`, and `TypeSize`. Concrete ops include `get_tile`, `zero`, `copy_tile`, `tile_load`, `tile_store`, `load_tile_slice`, `store_tile_slice`, `insert_tile_slice`, `extract_tile_slice`, `outerproduct`, 2-way/4-way widening outer product families (`fmopa`, `fmops`, `smopa`, `smops`, `umopa`, `umops`, `sumopa`, `sumops`, `usmopa`, `usmops` variants), and `streaming_vl`.

## Control Flow
Ops use TableGen traits to encode purity, memory effects, type matching, optional operand segment sizing, mask pairing, tile/accumulator compatibility, and element width rules. High-level ArmSME pipelines allocate tile IDs, legalize vectors, fuse outer products, and lower these ops to intrinsic wrappers.

## Dependencies
It includes `ArmSME.td`, enum/op base definitions, side-effect interfaces, LLVM op base support, and infer type interfaces. Generated artifacts are configured by `IR/CMakeLists.txt`.

## Integration Points
These ops are the main ArmSME IR surface. Transform passes declared under `Transforms` use them for tile allocation, outer product fusion, and vector legalization. Lowering to LLVM uses intrinsic ops from `ArmSMEIntrinsicOps.td`.

## Risks
Scalable tile shapes and mask constraints are easy to get wrong. Tile ID allocation rules are tied to element size and ISA limits. Widening outer product semantics depend on packing order, accumulator chaining, and element signedness; incorrect fusion can silently change numerical results.

## Test/Build Signals
Build signals include generated op, enum, attribute, interface, and conversion includes. Tests should cover parser/printer formats, verifier errors for invalid tile/mask/memref shapes, tile ID verification, outer product fusion examples, vector legalization, and lowering to intrinsics.
