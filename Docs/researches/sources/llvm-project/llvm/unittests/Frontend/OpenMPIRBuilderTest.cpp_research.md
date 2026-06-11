# Research: sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp/chunk-ec038941e385-00001-of-00002_research.md` |
| 2 | 262144-336470 | `Docs/researches/chunks/sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp/chunk-ec038941e385-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-ec038941e385-00001-of-00002`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp`

Partial chunk of a large LLVM gtest suite validating `llvm::OpenMPIRBuilder` IR generation contracts. It builds synthetic LLVM modules/functions, invokes OpenMP IRBuilder APIs, then inspects CFG shape, runtime calls, attributes, metadata, argument types, and verifier validity.

**Purpose and coverage:** tests visible here cover barriers/cancellation, debug locations, host/GPU `parallel`, canonical loops, loop collapse/tiling/SIMD/unroll, static/dynamic workshare loops, `master`/`masked`/`critical`/`ordered`/`single`/`sections`, atomics, reductions, scan reductions, offload mapper globals/calls, `target data`, and `target` region outlining.

**Important symbols and helpers:**
- `OpenMPIRBuilderTest`: fixture creates `Module`, one test `Function`, entry `BasicBlock`, and a real `DILocation`.
- `ASSERT_EXPECTED_INIT*`, `FINICB_WRAPPER`, `BODYGENCB_WRAPPER`, `LOOP_BODYGENCB_WRAPPER`: adapt LLVM `Expected`/`Error` APIs to gtest assertions.
- `createPrintfCall`: synthetic side-effect consumer for loop IVs and captured values.
- `verifyDFSOrder` / `verifyListOrder`: structural CFG/block-list checks.
- `findCalls`, `findSingleCall`, `getSchedKind`: runtime-call discovery and schedule mapping.
- `buildSingleLoopFunction`: reusable canonical-loop test generator.
- Reduction helpers: `sumReduction`, `xorReduction`, atomic variants, `isSimpleBinaryReduction`, `findGEPZeroOne`, aggregate tracing helpers.

**Dependencies:** LLVM IR core APIs, OpenMP frontend constants/device constants/IRBuilder, `BasicBlockUtils`, `PassBuilder` loop analysis, verifier, debug info builders, gtest/gmock, and OpenMP runtime ABI enums/functions from `omp`.

**Configuration and ABI-sensitive checks:** tests explicitly toggle `OMPBuilder.Config.IsTargetDevice`, `Config.setIsGPU`, and full `OpenMPIRBuilderConfig`. GPU tests install a target-like data layout and verify address-space/pointer expectations. Runtime ABI checks assert exact symbols and argument shapes including `__kmpc_fork_call`, `__kmpc_parallel_60`, `__kmpc_cancel_barrier`, `__kmpc_for_static_init_*`, `__kmpc_dispatch_init_4u`, `__kmpc_reduce`, `__tgt_target_data_*_mapper`, and `__tgt_target_kernel*`.

**Integration role:** this file is a regression contract for generated LLVM IR rather than OpenMP source semantics. It pins how frontend lowering should interact with the OpenMP runtime ABI, target offload metadata/globals, outlined functions, reduction helper functions, loop metadata, atomic operations, and verifier-valid CFG construction.

**Risks and brittleness:** many tests depend on exact instruction order, basic-block order, runtime function names, call counts, argument indices, and user iteration order. Changes in legal but differently structured IR may break tests. Target/offload tests are especially sensitive to data layout, pointer address spaces, propagated function attributes, and debug locations. Atomic struct coverage explicitly guards element-size vs pointer-size bugs for `__atomic_store`/`__atomic_load`.

**Study notes:** read this as executable documentation for `OpenMPIRBuilder` API expectations. For loop work, focus on `CanonicalLoopInfo` invariants and how transformations rewrite IVs/trip counts. For runtime lowering, track the exact ABI calls and where thread IDs/idents are threaded. For target/offload, study mapper allocas, maptype/mapname globals, outlined kernel naming, launch fallback, and device pointer handling.

### Chunk 2: `chunk-ec038941e385-00002-of-00002`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPIRBuilderTest.cpp`

This chunk contains LLVM unit tests for `OpenMPIRBuilder`, focused on OpenMP target offloading, task/taskgroup lowering, iterator loops, scope directives, offload metadata, debug info preservation, and helper block manipulation.

Purpose:
- Verifies generated LLVM IR shape for OpenMP constructs emitted by `OpenMPIRBuilder`.
- Exercises both host-side and target-device code paths.
- Checks runtime calls, outlined functions, offload entries, metadata, debug records, block structure, and verifier validity.

Important symbols and APIs:
- `OpenMPIRBuilder`
  - `initialize()`, `finalize()`
  - `setConfig()`
  - `createTarget()`
  - `createTask()`
  - `createTaskgroup()`
  - `createIteratorLoop()`
  - `createScope()`
  - `emitOffloadingArraysArgument()`
  - `emitOffloadingArraysAndArgs()`
  - `registerTargetGlobalVariable()`
  - `createOffloadEntriesAndInfoMetadata()`
  - `createOffloadEntry()`
  - `fuseLoops()`
- Configuration and data structures:
  - `OpenMPIRBuilderConfig`
  - `TargetRegionEntryInfo`
  - `TargetKernelRuntimeAttrs`
  - `TargetKernelDefaultAttrs`
  - `TargetDataInfo`
  - `MapInfosTy`
  - `DependenciesInfo`
  - `DependData`
  - `AffinityData`
  - `OffloadEntriesInfoManager`
  - `CanonicalLoopInfo`
- Runtime functions checked:
  - `__tgt_target_kernel`
  - `__kmpc_target_init`
  - `__kmpc_target_deinit`
  - `__kmpc_global_thread_num`
  - `__kmpc_omp_task_alloc`
  - `__kmpc_omp_task`
  - `__kmpc_omp_task_with_deps`
  - `__kmpc_omp_task_begin_if0`
  - `__kmpc_omp_task_complete_if0`
  - `__kmpc_omp_reg_task_with_affinity`
  - `__kmpc_taskgroup`
  - `__kmpc_end_taskgroup`
  - `__kmpc_barrier`

Dependencies:
- LLVM IR construction and inspection APIs:
  - `IRBuilder`
  - `Module`, `Function`, `BasicBlock`
  - `CallInst`, `StoreInst`, `LoadInst`, `AllocaInst`, `GetElementPtrInst`, `CondBrInst`
  - `GlobalVariable`, `ConstantStruct`, `ConstantArray`, `ConstantInt`
- LLVM debug metadata:
  - `DIBuilder`
  - `DISubprogram`
  - `DILocation`
  - `DILocalVariable`
  - `DbgVariableRecord`
  - `DIArgList`
  - `DIExpression`
- LLVM verification:
  - `verifyModule`
  - `verifyFunction`
- GoogleTest assertions and matchers:
  - `TEST_F`
  - `EXPECT_*`, `ASSERT_*`
  - `testing::NotNull`
  - `testing::UnorderedElementsAre`

Integration role:
- These tests guard the ABI-facing contract between LLVM’s OpenMP IR builder and the OpenMP runtime.
- Target-region tests validate offload kernel outlining, kernel environment constants, execution mode globals, target init/deinit calls, fallback host calls, and propagation of target attributes.
- Task tests validate task allocation layout, captured data copying, tied/untied flags, final/if clauses, dependency arrays, affinity registration, and outlined task wrapper signatures.
- Taskgroup tests verify runtime begin/end calls and ordering around nested tasks and control flow.
- Iterator-loop tests validate generated canonical iterator loop structure and reject invalid body generation that branches outside the expected loop body.
- Scope directive tests verify whether `__kmpc_barrier` is emitted based on `nowait`.
- Offload-entry tests validate host metadata and GPU kernel attributes.
- Debug-related tests ensure transformed target-region IR preserves or correctly adjusts debug variable records.

Risks and fragile areas:
- Many checks depend on exact instruction ordering, block names, argument positions, and use-list behavior. These tests may break under valid IR restructuring.
- Some assertions inspect runtime function calls via `user_back()` or iteration over users, which can be sensitive to use-list ordering.
- Offload ABI checks rely on exact argument numbers and constant flag values, especially task flags, dependency layouts, and kernel launch arguments.
- Debug-record logic is subtle: debug variable locations must remain anchored to valid parent blocks, while multi-location records are expected to be poisoned when no single anchor is valid.
- `CreateTaskgroupWithTasks` appears to derive both task allocation calls from `*TaskAllocFn->users().begin()` and `begin()++`; this is a suspicious pattern because post-increment on a temporary iterator may not access the second user as intended.
- Target-device tests assume outlined function names such as `__omp_offloading_1_2_parent_l3`, weak ODR linkage, and implicit argument counts.
- Non-contiguous offload array behavior distinguishes global constants from runtime allocas for sizes; this matters for binary/offload ABI compatibility.

Study notes:
- `createTarget()` is tested in both host launch and target-device outlining modes. On device, the outlined function contains OpenMP target init/deinit control flow and an execution-mode global retained through `llvm.compiler.used`.
- Generic and SPMD execution modes are represented using `OMP_TGT_EXEC_MODE_GENERIC` and `OMP_TGT_EXEC_MODE_SPMD`.
- Target kernel runtime attributes can pass loop trip count into generated kernel arguments; this chunk checks that `1000` is stored into the kernel argument array.
- Task allocation data size and shared-size checks show how captured values affect runtime task payload layout.
- `createTask()` with `if` lowers to conditional execution: normal task scheduling in the true branch, and immediate `if0` begin/body/complete calls in the false branch.
- `createTask()` with dependencies emits `__kmpc_omp_task_with_deps` and builds a dependency info array containing kind, size, and pointer-address fields.
- `createTaskgroup()` wraps generated body IR between `__kmpc_taskgroup` and `__kmpc_end_taskgroup`, preserving expected DFS ordering across branches.
- Helper tests for `splitBB` and `spliceBB` specifically cover debug-location preservation and trailing debug records.
- `FuseLoopRangeNoDeadBlocks` is a regression test ensuring loop fusion does not leave unreachable non-entry blocks after fusing a subset of loops.
