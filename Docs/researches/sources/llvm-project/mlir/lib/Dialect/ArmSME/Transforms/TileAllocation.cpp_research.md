# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/Transforms/TileAllocation.cpp

## Purpose

`TileAllocation.cpp` assigns Arm SME ZA virtual tile IDs to tile-producing and tile-consuming operations at `func.func`/`FunctionOpInterface` scope. It implements a greedy linear-scan-like allocator over CF-level control flow, prepares branch operands with explicit tile copies, coalesces compatible live ranges, spills only to in-memory tile IDs when physical ZA tiles are exhausted, and writes tile IDs back to ArmSME tile operations.

## Important APIs/data structures

- `mlir::arm_sme::allocateSMETiles(FunctionOpInterface function, bool dumpRanges)` is the public entry point.
- `TestTileAllocationPass` exposes test/preprocess behavior through generated pass infrastructure.
- `TileMask` models overlapping ZA tile register classes for `.b`, `.h`, `.s`, `.d`, and `.q` tile shapes.
- `getMasks(ArmSMETileType)` maps an ArmSME tile type to the legal tile masks for that type.
- `TileAllocator` tracks `tilesInUse`, allocates physical tile IDs, acquires/releases reserved IDs, and allocates monotonic in-memory spill IDs from `kInMemoryTileIdBase`.
- `LiveRange` stores non-overlapping half-open intervals in `llvm::IntervalMap`, the MLIR `Value`s covered by the range, and the assigned tile ID.
- Key helpers include `preprocessForTileAllocation`, `generateOperationNumbering`, `gatherTileLiveRanges`, `coalesceTileLiveRanges`, `allocateTilesToLiveRanges`, and `assignTileIdsAndResolveTrivialConflicts`.

## Control Flow

The allocator first rewrites conditional branches carrying tile values through copy blocks, then inserts `arm_sme.copy_tile` operations before `cf.br` tile operands. It numbers operations in dominance/topological order and rejects nested ArmSME tile operations that indicate unflattened control flow.

Liveness data builds per-value live intervals for block arguments, live-ins, and operation results. Non-overlapping live ranges are coalesced across block arguments and predecessors, and across ArmSME tile op results and tile operands, to reduce tile moves. The sorted ranges are then processed by a greedy allocator that maintains active and inactive sets, reserves IDs for inactive ranges with future overlap, and chooses spills using trivial-clone and latest-ending heuristics.

After allocation, tile IDs are assigned back to defining and consuming ArmSME tile ops. Redundant copies are folded, block argument predecessor IDs are validated, and trivial conflicts are resolved by cloning trivially cloneable tile ops. Finally, trivially dead tile ops are erased to avoid unnecessary LLVM conversion spills.

## Dependencies

The implementation depends on MLIR liveness analysis, dominance/topological block sorting utilities, ArmSME IR and transform helpers, ControlFlow and Func dialect ops, `llvm::IntervalMap`, `SetVector`, `TypeSwitch`, and ArmSME utility predicates such as `isValidSMETileVectorType`, `getSMETileType`, `isTileTypeGreaterOrEqual`, `isTriviallyCloneableTileOp`, `getTileOpOperand`, `hasTileResult`, and `eraseTriviallyDeadTileOps`.

## Integration Points

This file is part of the ArmSME transform pipeline before lowering to LLVM. It assumes SCF has already been converted to CF and integrates with ArmSME tile operations through `ArmSMETileOpInterface` and tile ID attributes. The test pass allows exercising only preprocessing or full tile allocation, and `dumpTileLiveRanges` feeds diagnostics for allocator behavior.

## Risks

The allocator is greedy and may spill even when a better global allocation exists. Correctness depends on branch preprocessing and liveness intervals accurately representing SSA-to-tile movement constraints. The ZA overlap masks encode architectural constraints; mistakes there can assign overlapping physical tiles. The pass currently rejects unflattened control flow and reports errors when non-trivial tile moves would be required. In-memory tile IDs are never reused, which is simple but may produce extra spill state.

## Test/build signals

Build signals include successful compilation of the ArmSME transforms library and generated pass definitions. Test signals include MLIR tests for tile allocation liveness, branch-copy insertion, block argument predecessor matching, spill selection, redundant copy folding, and failures on unconverted SCF/nested ArmSME tile ops. Debug output from `dumpLiveRanges` should show initial and coalesced ranges with consistent operation numbering.
