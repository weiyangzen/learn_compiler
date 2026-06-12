# Research: sources/llvm-project/mlir/lib/Dialect/OpenACC/Transforms/ACCImplicitRoutine.cpp

## Purpose
Applies OpenACC implicit routine rules by creating `acc.routine` declarations for functions called or addressed from compute regions and recursively from routines.

## Important APIs/data structures
The pass is `ACCImplicitRoutine`. It uses `routineCounter`, `accRoutinePrefix`, `RoutineOp`, `RoutineInfoAttr`, `CallOpInterface`, `FunctionOpInterface`, `SymbolTable`, `OpenACCSupport`, and a `std::queue` for recursive routine traversal.

## Control Flow
`runOnOperation` initializes the routine counter from existing routine ops, walks compute constructs to find direct symbolic callees, and creates implicit routine ops before callees when the symbol is not already device-valid. It then walks existing routine ops, skips bind-name routines for the active device type, and breadth-first traverses their callees, creating more implicit routines and enqueuing them.

## Dependencies
Depends on OpenACC transforms, OpenACC support analysis, call/function interfaces, builtin symbol attributes, and module symbol lookup.

## Integration Points
Feeds `ACCRoutineLowering`, `ACCRoutineToGPUFunc`, and `ACCImplicitDeclare`. The `acc.routine_info` attribute on functions is the bridge used by symbol-validity checks and later routine specialization.

## Risks
Cycle prevention relies on `OpenACCSupport::isValidSymbolUse` observing the newly added routine info; incorrect support behavior could allow repeated creation. Indirect calls through SSA values are skipped. Existing routine naming is counter-based and assumes current routine count is sufficient to avoid collisions.

## Test/build signals
Tests should cover direct calls in compute regions, recursive calls through routines, cycles, bind clauses, external/missing callees, already valid routine symbols, and implicit attribute emission.
