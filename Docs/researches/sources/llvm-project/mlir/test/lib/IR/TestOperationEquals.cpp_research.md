# Research: sources/llvm-project/mlir/test/lib/IR/TestOperationEquals.cpp

## Purpose
This file tests `OperationEquivalence::isEquivalentTo` by comparing two top-level operations in a module under configurable equivalence flags.

## Important APIs/Data Structures
- `TestOperationEqualPass` is an `OperationPass<ModuleOp>` registered as `test-operations-equality`.
- It uses `OperationEquivalence::Flags`, `IgnoreLocations`, `IgnoreCommutativity`, discardable attributes, and module body operation ordering.
- Control attributes include `test.includes_setup`, `strict_loc_check`, and `ignore_commutativity`.

## Control Flow
The pass validates that the module has exactly two top-level ops, or at least two with setup enabled. It compares the last two top-level operations, builds flags from attributes on the first operation, and prints whether they compare equal.

## Dependencies
The file depends on builtin ops and pass infrastructure.

## Integration Points
`registerTestOperationEqualPass()` makes the comparison available to lit tests for operation equivalence behavior.

## Risks
The pass relies on module body order and only compares the final two operations. Attribute names invert some behavior, such as `ignore_commutativity` enabling the `IgnoreCommutativity` flag.

## Test/Build Signals
Signals include pass failure on wrong top-level op count and printed `compares equals` or `compares NOT equals` lines with the first op's attributes.
