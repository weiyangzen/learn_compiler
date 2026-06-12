# Research: sources/llvm-project/mlir/include/mlir/Dialect/Bufferization/Transforms/BufferViewFlowAnalysis.h

## Purpose
Declares analyses for buffer view dependency flow and origin comparison.

## Important APIs/Data Structures
`BufferViewFlowAnalysis` exposes dependency maps, `resolve`, `resolveReverse`, `remove`, `rename`, and `mayBeTerminalBuffer`. `BufferOriginAnalysis` exposes `isSameAllocation`.

## Control Flow
The analysis walks an operation, records immediate forward and reverse dependencies between view-related values, then resolves transitive aliases for placement and origin queries.

## Dependencies
It depends on MLIR operations/values and LLVM pointer sets/maps.

## Integration Points
Used by buffer placement utilities and passes that must understand whether views share a backing allocation.

## Risks
The analysis only discovers aliases created on top of a specified view; callers must start from the right alloc/argument to get complete information. IR rewrites require `rename`/`remove` updates.

## Test/Build Signals
Tests for subview/cast/select view dependencies, same-allocation queries, and buffer placement after IR rewrites validate it.
