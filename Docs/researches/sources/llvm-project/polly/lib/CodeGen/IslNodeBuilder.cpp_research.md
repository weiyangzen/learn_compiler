# Research: sources/llvm-project/polly/lib/CodeGen/IslNodeBuilder.cpp

## Purpose
`IslNodeBuilder.cpp` translates isl AST nodes for a Polly SCoP into LLVM IR. It is the central bridge from schedule-tree/codegen decisions to concrete loops, branches, statement copies, invariant-load preloads, runtime checks, and optional OpenMP outlining.

## Important APIs/data structures
The file implements `IslNodeBuilder` methods such as `create`, `createForSequential`, `createForParallel`, `createIf`, `createUser`, `createNewAccesses`, `preloadInvariantEquivClass`, `allocateNewArrays`, `addParameters`, `generateSCEV`, and `createRTC`. It relies on `isl::ast_node`, `isl::ast_expr`, `isl::id_to_ast_expr`, Polly's `Scop`, `ScopStmt`, `MemoryAccess`, `ScopArrayInfo`, `InvariantEquivClassTy`, `BlockGenerator`, `RegionGenerator`, `IslExprBuilder`, `ScopAnnotator`, LLVM `LoopInfo`, `DominatorTree`, `ScalarEvolution`, and `ValueMapT`. Command-line knobs include runtime-check printing, forced expression regeneration, target cache-line alignment, and GNU vs LLVM OpenMP backend selection.

## Control flow
Top-level `create` dispatches by isl AST node type. For-loop nodes either become scalar LLVM loops through `createLoop` or parallel outlined loops through a `ParallelLoopGenerator` backend. Parallel generation collects referenced values, materializes outer-loop induction values, creates a subfunction, swaps analysis state to that subfunction, remaps `ValueMap`, `IDToValue`, and outside-loop SCEVs, emits the loop body, then restores caller state. User nodes resolve the associated `ScopStmt`, build new access expressions, and either emit copy statements or delegate to block/region generators. Before codegen, parameters and invariant loads may be materialized; runtime checks are emitted with overflow tracking.

## Dependencies
This file depends heavily on Polly codegen headers, SCoP metadata, ISLTools, SCEV utilities, VirtualInstruction, LLVM IR construction and analysis, and isl C/C++ APIs for AST, sets, maps, values, and schedules. Parallel loops integrate with `LoopGeneratorsGOMP.cpp` or `LoopGeneratorsKMP.cpp`.

## Integration points
It is called by Polly's code generation pass after an isl AST has been built. It updates generated CFG analyses, creates new arrays used by imported/transformed schedules, informs alias annotation, feeds statement codegen, and records outlined parallel subfunctions. Its runtime-check output feeds `executeScopConditionally` from `Utils.cpp`.

## Risks
The highest risk is stale or cross-function IR values after outlining; the code contains explicit remapping and debug assertions to catch that. Invariant-load preloading can recurse through base pointers and dimension sizes; recursion forces a conservative failure path. Bounds and runtime checks assume representable integer operations and bail out on large isl integers. New array allocation assumes constant dimension SCEVs. Any mismatch between isl access domains and statement domains can become invalid IR or wrong memory accesses.

## Test/build signals
Build coverage comes from Polly codegen and OpenMP backend builds. Behavioral signals should include SCoP codegen tests for sequential loops, parallel loops with both GNU and LLVM OpenMP, invariant-load hoisting, generated arrays, copy statements, runtime-check overflow fallback, and imported access relations. Debug assertions around access-domain coverage and subfunction value ownership are important during LLVM assertion builds.
