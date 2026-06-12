# Research: sources/llvm-project/mlir/include/mlir/IR/UseDefLists.h

## Purpose
Defines the generic use-def list machinery underlying MLIR SSA values and operands.

## Important APIs and Data Structures
`detail::IROperandBase` manages intrusive use-list links with `nextUse` and back pointers. `IROperand<DerivedT, IRValueT>` stores a referenced value and updates its use list on assignment/drop. `IRObjectWithUseList<OperandType>` owns the first use and provides `dropAllUses`, `replaceAllUsesWith`, `shuffleUseList`, use/user ranges, and predicates. `ValueUseIterator` and `ValueUserIterator` traverse uses and users.

## Control Flow
Setting an operand removes it from its current list, assigns the new value, and inserts into that value's use list. Dropping clears the link and nulls the value. Replacement walks current uses and retargets each operand. Shuffling rebuilds intrusive links according to caller-provided indices.

## Dependencies
Depends on `Location.h`, LLVM `PointerIntPair`, iterator ranges, and operation/value classes supplied by users of the templates.

## Integration Points
`Value.h` specializes this machinery through `OpOperand` and `ValueImpl`. Operation operand storage uses it to keep SSA use lists current during IR mutation.

## Risks
The intrusive list is sensitive to move operations and invalid shuffle indices. Copying operands is intentionally disabled. Clients must not mutate lists while iterating unless using patterns that tolerate link changes.

## Test and Build Signals
Tests should cover operand assignment, drop, replace-all-uses, use/user iteration, move construction in operand vectors, empty/one-use predicates, and shuffled use-list order.
