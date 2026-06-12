# Research: sources/llvm-project/mlir/test/lib/IR/TestUseListOrders.cpp

## Purpose
This file verifies that MLIR value use-list order can be shuffled and preserved through bytecode roundtrip for bytecode versions that support use-list order encoding.

## Important APIs/Data Structures
- `TestPreserveUseListOrders` is an `OperationPass<ModuleOp>` registered as `test-verify-uselistorder`.
- Option `rng-seed` initializes a deterministic `std::default_random_engine`.
- The pass uses `Value::shuffleUseList`, `bytecode::getUseID`, `BytecodeWriterConfig`, `parseSourceString`, `OwningOpRef`, and maps from value IDs to reference use orders.

## Control Flow
The pass clones the module, numbers all operations, walks block arguments and op results, randomly permutes use lists with more than one use, and records the resulting use IDs. It roundtrips the clone through bytecode version 3, renumbers operations in the parsed module, and verifies every relevant use list matches the recorded order. If version 3 roundtrip fails, it tries version 2 on the original module to separate input IR problems from use-list preservation failures.

## Dependencies
The file depends on bytecode writer/encoding, builtin ops, owning op references, parser support, pass infrastructure, and C++ random/numeric utilities.

## Integration Points
`registerTestPreserveUseListOrders()` registers the pass for bytecode tests that assert deterministic use-list order preservation.

## Risks
The value ID scheme depends on walking block arguments and operation results in the same order before and after roundtrip. Random shuffling is deterministic only with a fixed seed. Version fallback behavior can mask original IR parse issues by returning without signalling failure.

## Test/Build Signals
Expected signals are pass success for bytecode version 3 preserving shuffled use lists and emitted errors pinpointing values with mismatched use-list order.
