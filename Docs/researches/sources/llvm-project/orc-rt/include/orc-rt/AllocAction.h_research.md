# Research: sources/llvm-project/orc-rt/include/orc-rt/AllocAction.h

## Purpose
Defines allocation finalize/deallocate action abstractions for ORC-RT memory management.

## Important APIs/Data Structures
Key types are `AllocActionFn`, `AllocActionFunction`, `AllocAction`, and `AllocActionPair`. `AAHandlerTraits` extracts handler argument tuples for deserialization.

## Control Flow
`AllocActionFunction::handle` deserializes an argument buffer into a tuple and applies a handler, returning a `WrapperFunctionBuffer`. `AllocAction::operator()` invokes the stored function pointer with serialized argument data. Declarations for `runFinalizeActions` and `runDeallocActions` define ordered action execution.

## Dependencies
Depends on `orc-rt/Error.h`, `orc-rt/WrapperFunction.h`, tuples/apply through included headers, and `<vector>`.

## Integration Points
Used by memory services such as `SimpleNativeMemoryMap` to run finalize actions at initialization time and deallocation actions during teardown.

## Risks
Calling a null `AllocAction` asserts. Function pointers are serialized elsewhere as executor addresses, so ABI compatibility matters. The comment for `runDeallocActions` contains a spelling error but the contract is clear.

## Test/Build Signals
Compile coverage comes from memory map and SPS serialization users. Runtime tests should validate finalize rollback and reverse deallocation ordering.
