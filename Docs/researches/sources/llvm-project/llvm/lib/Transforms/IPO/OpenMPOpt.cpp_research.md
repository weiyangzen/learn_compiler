# Research: sources/llvm-project/llvm/lib/Transforms/IPO/OpenMPOpt.cpp

Source group: `group-006651-854aa8bbc7e7`
Grouped report: `Docs/researches/groups/group-006651-854aa8bbc7e7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/OpenMPOpt.cpp`
Implements LLVM’s OpenMP-specific IPO pass in both module and CGSCC forms. The file mixes direct IR rewrites with Attributor-driven abstract attributes to optimize host/device OpenMP code: runtime call deduplication, dead parallel-region deletion, GPU deglobalization to shared memory, barrier elimination, generic-to-SPMD kernel conversion, and generic-mode state-machine specialization.

Important symbols and configuration:
- `OpenMPOptPass::run` and `OpenMPOptCGSCCPass::run` are the public pass entrypoints.
- Hidden `cl::opt` flags gate almost every feature, notably `openmp-opt-disable-*`, `openmp-opt-enable-merging`, `openmp-opt-max-iterations`, `openmp-opt-shared-limit`, and debug/remark print flags.
- `STATISTIC(...)` counters expose optimization coverage/results.
- `KernelInfo` namespace hard-codes constant-struct field indices for the runtime kernel environment and provides extractors like `getExecModeFromKernelEnvironment`; this is ABI/layout-sensitive.
- `OMPInformationCache` is the central registry for OpenMP runtime functions (`RFIs`), internal control vars (`ICVs`), runtime use tracking, runtime availability checks, and OpenMPIRBuilder setup.
- Core Attributor AAs:
  - `AAICVTracker*`: tracks/folds ICV getter/setter values, currently mainly `ICV_nthreads`.
  - `AAExecutionDomainFunction`: models initial-thread-only execution and aligned-barrier regions; drives barrier elimination and no-op fence reasoning.
  - `AAHeapToSharedFunction`: rewrites `__kmpc_alloc_shared`/`free_shared` pairs into shared-memory globals when executed by a single thread and size is constant.
  - `AAKernelInfo*`: kernel-centric analysis for reachable parallel regions, SPMD compatibility, nested parallelism, kernel-env mutation, guarded-region insertion, and custom generic-mode worker state machine construction.
  - `AAFoldRuntimeCallCallSiteReturned`: folds runtime queries like `__kmpc_is_spmd_exec_mode`, `__kmpc_parallel_level`, and some hardware bounds calls.
- `OffloadArray` plus `hideMemTransfersLatency` handle `__tgt_target_data_begin_mapper` splitting into `issue`/`wait` forms.

Dependencies and integration role:
- Heavy dependence on LLVM Attributor APIs, `OpenMPIRBuilder`, CFG utilities (`SplitBlock`), call-graph updating, dominance/liveness/value-tracking, and runtime metadata from `OMPKinds.def`.
- Device behavior depends on module flags (`openmp`, `openmp-device`), target triple, and kernel attributes (`kernel`, calling convention, team/thread bound attrs).
- The module pass internalizes device functions first when possible, then runs Attributor with OpenMP-specific callbacks and optional runtime folding/state-machine rewriting.
- The CGSCC pass handles more local transformations like deleting read-only parallel regions, deduplicating runtime calls, optional memory-transfer latency hiding, and parallel-region merging.

Risks and sharp edges:
- Many analyses are intentionally conservative and invalidate to pessimistic fixpoints on unknown callees, indirect uses, missing call edges, or nonlocal memory effects; behavior is correct-first, not aggressive-first.
- Several helpers are CFG-local or pattern-based rather than fully general. Examples: `OffloadArray::getValues` requires same basic block; `canBeMovedDownwards` only scans within a block; region merging is same-BB only.
- Kernel-environment mutation assumes a stable runtime struct layout. Any runtime ABI drift would silently break transformations.
- State-machine/SPMD rewrites are device-runtime sensitive and guarded by `runtimeFnsAvailable`; post-link mode forbids creating calls to missing runtime symbols.
- Barrier elimination relies on execution-domain reasoning plus `llvm.assume`; incorrect assumptions could create UB, so the pass explicitly removes related assumes when deleting barriers.
- Shared-memory replacement is limited by `SharedMemoryLimit`, constant-size requirement, single-free expectation, and possible interaction with `AAHeapToStack`.

Study notes:
- Read this file top-down as three layers: runtime/ICV discovery (`OMPInformationCache`), standalone IR transforms (`mergeParallelRegions`, `deduplicateRuntimeCalls`, `hideMemTransfersLatency`), then Attributor AAs.
- `AAKernelInfoFunction::manifest` is the key payoff point for GPU kernels: it decides between SPMD conversion, custom state machine, or leaving generic mode intact.
- `registerAAs` and `registerAAsForFunction` are the orchestration points showing which analyses are required for which optimization.
- `rewriteDeviceCodeStateMachine` is separate from `AAKernelInfo`’s custom state machine build: it first replaces problematic function-pointer uses with private IDs so later direct-call assumptions hold.
- Bottom-of-file helpers `isOpenMPKernel`, `getDeviceKernels`, `containsOpenMP`, and `isOpenMPDevice` define how the rest of the pass recognizes relevant modules/functions.
