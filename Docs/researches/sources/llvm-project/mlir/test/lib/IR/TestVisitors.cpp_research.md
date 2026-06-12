# Research: sources/llvm-project/mlir/test/lib/IR/TestVisitors.cpp

## Purpose
This file tests MLIR IR visitors for operations, blocks, and regions across traversal orders, dominance iterators, erasure callbacks, and direct block/region walkers.

## Important APIs/Data Structures
- `TestIRVisitorsPass` is an `OperationPass<>` registered as `test-ir-visitors`.
- It exercises `Operation::walk`, `Block::walk`, `Region::walk`, `WalkOrder::PreOrder`, `WalkOrder::PostOrder`, `ReverseIterator`, `ForwardDominanceIterator`, and `ReverseDominanceIterator`.
- Helper printers describe regions, blocks, and operations.

## Control Flow
The pass prints pure traversal orders, invokes block and region walkers for operations carrying marker attributes, clones the IR to test erasing operations and blocks with `WalkResult::skip`, then tests post-order erasure callbacks that do not return skip.

## Dependencies
The file depends on builtin ops, IR iterators, function interfaces, and pass infrastructure.

## Integration Points
`registerTestIRVisitorsPass()` exposes the visitor scenarios for lit tests that compare traversal and erasure order output.

## Risks
Erasure tests intentionally mutate cloned IR and must carefully drop uses before erasing blocks or operations. Dominance iterator tests only run from function-like operations and skip graph regions as configured.

## Test/Build Signals
Expected output includes labeled traversal sections, `Visiting` lines, `Erasing` lines, and `Cannot erase` messages for blocks with remaining uses.
