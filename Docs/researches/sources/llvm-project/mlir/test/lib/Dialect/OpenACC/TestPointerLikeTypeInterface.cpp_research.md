# Research: sources/llvm-project/mlir/test/lib/Dialect/OpenACC/TestPointerLikeTypeInterface.cpp

## Purpose
Tests the OpenACC `PointerLikeType` interface by walking marked operations and invoking allocation, free, copy, load, store, and cast generation hooks.

## Important APIs/Data Structures
- `OperationTracker` listens to `OpBuilder` insertions and records generated operations.
- `TestPointerLikeTypeInterfacePass` exposes `test-mode` values `walk`, `alloc`, `copy`, `free`, `load`, `store`, and `cast`.
- `PointerCandidate` records an operation, result value, and `PointerLikeType` for later generation tests.
- Interface calls under test include `genAllocate`, `genFree`, `genCopy`, `genLoad`, `genStore`, `genCast`, and `getElementType`.

## Control Flow
In `walk` mode the pass prints marked operations and whether results implement `PointerLikeType`. In generation modes it first collects candidates from attributes such as `test.ptr`, `test.src_ptr`, `test.dest_ptr`, `test.value`, or `test.cast`, then creates a listener-backed builder after each operation and calls the selected interface hook. Success/failure and inserted operations are printed.

## Dependencies
- Arith, Func, MemRef, and OpenACC dialects; OpBuilder listener support; Pass APIs; and LLVM command-line option support.

## Integration Points
- Registered by `registerTestPointerLikeTypeInterfacePass()` and aggregated by `registerTestOpenACC()`.
- Relies on test IR attributes to select candidates without hard-coding operation classes.

## Risks
- Mode strings are unchecked beyond branch selection; an unknown mode silently performs no generation.
- Store mode synthesizes constants only for int/index and float element types, so other pointer element types intentionally fail.
- The dispatch type for casts comes from either source or destination if it implements the interface, which can hide asymmetric cast support.

## Test/Build Signals
Test signal is stderr text showing interface dispatch results and the exact generated operations inserted after marked operations.
