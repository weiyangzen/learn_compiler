# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSME/IR/ArmSMEOpInterfaces.h

## Purpose
This header exposes ArmSME operation interfaces, especially the tile operation interface used by ops that read, write, or produce SME tiles.

## Important APIs/Data Structures
It declares `mlir::arm_sme::detail::verifyArmSMETileOpInterface(Operation *)`, defines `kInMemoryTileIdBase = 16`, and includes generated `ArmSMEOpInterfaces.h.inc`. Generated interface methods come from `ArmSMEOps.td`, including tile ID accessors and `getTileType`.

## Control Flow
Generated op classes implementing `ArmSMETileOpInterface` use the verifier hook declared here. Tile allocation and lowering query or assign tile IDs through the interface, and `isInMemoryTile` distinguishes tile IDs at or above the in-memory base.

## Dependencies
It includes `mlir/Dialect/Vector/IR/VectorOps.h` for vector-related interface types and relies on generated interface files from `IR/CMakeLists.txt`.

## Integration Points
Tile allocation, ArmSME transforms, and utility functions operate on `ArmSMETileOpInterface` rather than concrete op classes. This enables uniform handling of `get_tile`, `zero`, tile load/store/slice ops, and outer product ops.

## Risks
The in-memory tile ID base is a semantic constant tied to the SME ISA's virtual tile ID space. Verifier or interface changes can affect all tile ops. Missing generated includes break both op definitions and utility users.

## Test/Build Signals
Build signals are generation and compilation of `ArmSMEOpInterfaces.*.inc`. Tests should verify tile ID validation, interface dispatch on all tile ops, and behavior around tile IDs below and above `kInMemoryTileIdBase`.
