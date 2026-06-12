# Research: sources/llvm-project/mlir/include/mlir/Analysis/Liveness.h

## Purpose
`Liveness.h` declares a traditional MLIR liveness analysis for values and blocks below a top-level operation. It computes live-in/live-out sets for blocks and can answer where a value is live or whether a value is dead after an operation.

## Important APIs/Data Structures
`Liveness` owns the analyzed `Operation *` and a `DenseMap<Block *, LivenessBlockInfo>`. Public APIs include `getLiveIn`, `getLiveOut`, `getLiveness`, `resolveLiveness`, `isDeadAfter`, `print`, and `dump`.

`LivenessBlockInfo` stores one block plus unordered `SmallPtrSet<Value, 16>` live-in and live-out sets. It exposes membership checks, start/end operation lookup for a value inside a block, and `currentlyLiveValues(Operation *)`.

## Control Flow
Constructing `Liveness` invokes `build`, which initializes internal block mappings and runs a fixpoint algorithm over regions attached to the top-level operation. Live-in and live-out values are propagated across block boundaries until stable. Per-value queries then inspect the block-level data and, for detailed operation ranges, scan operations in relevant blocks.

## Dependencies
The header depends on MLIR `Block`, `Operation`, `Region`, and `Value` concepts, plus LLVM `ArrayRef`, `DenseMap`, and `SmallPtrSet`. It uses `std::vector` to return unordered operation lists for value liveness.

## Integration Points
Compiler passes use `Liveness` to reason about dead values, buffer lifetimes, deallocation insertion, and transformations sensitive to last use. Block-level live-in/live-out data can feed region-level control-flow transformations, while `isDeadAfter` and `currentlyLiveValues` support local operation-level decisions.

## Risks
Detailed queries are documented as computationally expensive and not cached, so repeated per-operation liveness requests can be costly. Returned sets and operation lists are unordered. The analysis reflects the IR at construction time and must be rebuilt after structural or use-def changes. The analysis takes an expansive view of being live for operations that define, contain, or fully consume values, which callers must interpret carefully.

## Test/Build Signals
Tests should cover single-block uses, multi-block live-in/live-out propagation, nested regions, block arguments, values live through terminators, `isDeadAfter` at last use, and `currentlyLiveValues` around defining and consuming operations. Build changes would typically arise from MLIR IR API changes or container type updates.
