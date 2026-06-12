# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenMP/OpenMPToLLVMIRTranslation.cpp

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_11a9c27ded0c_0001: lines 1-6179
- chunk_31fdcd86f57b_0002: lines 6180-8942

## Synthesized Findings

### chunk_11a9c27ded0c_0001 lines 1-6179

# Chunk Research: chunk_11a9c27ded0c_0001

Source path: `sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenMP/OpenMPToLLVMIRTranslation.cpp`  
Line range: 1-6179

## Scope and Purpose

This chunk is the first 6179 lines of MLIR's OpenMP dialect to LLVM IR translation implementation. It sets up the translation helper machinery and implements most host-side OpenMP construct lowerings through `llvm::OpenMPIRBuilder`, including region conversion, alloca insertion tracking, reductions, privatization, tasks, taskloops, worksharing loops, canonical loop transformations, SIMD, atomics, cancellation, threadprivate, declare-target reference handling, and the first portion of target/offload map-data assembly.

The chunk starts with the translation-unit includes and local helper types. It ends inside the target map-data subsystem immediately after `processIndividualMap`; the later parent/member map combination functions and the actual target-region translators continue after this chunk.

## APIs and Entry Points

The externally visible translation interface is not defined in this range, but this chunk provides the static implementation routines that later dispatch code calls:

- Common helpers: `convertToScheduleKind`, `checkImplementationStatus`, `handleError`, `findAllocInsertPoints`, `findCurrentLoopInfo`, `convertOmpOpRegions`, and `inlineConvertOmpRegions`.
- Region constructs: `convertOmpMasked`, `convertOmpMaster`, `convertOmpCritical`, `convertOmpOrdered`, `convertOmpOrderedRegion`, `convertOmpSections`, `convertOmpScope`, `convertOmpSingle`, `convertOmpTeams`, and `convertOmpParallel`.
- Reduction/private-data helpers: `PrivateVarsInfo`, `collectReductionDecls`, reduction generator factories, `allocReductionVars`, `initReductionVars`, `createReductionsAndCleanup`, `allocatePrivateVars`, `initPrivateVars`, `copyFirstPrivateVars`, and `cleanupPrivateVars`.
- Task helpers and translators: `TaskContextStructManager`, `IteratorInfo`, affinity/depend builder helpers, `convertOmpTaskOp`, `convertOmpTaskloopWrapperOp`, `computeTaskloopBounds`, `convertOmpTaskloopContextOp`, `convertOmpTaskgroupOp`, and `convertOmpTaskwaitOp`.
- Loop/SIMD translators: `convertOmpWsloop`, `convertOmpLoopNest`, `convertOmpCanonicalLoopOp`, `applyUnrollHeuristic`, `applyTile`, `applyFuse`, and `convertOmpSimd`.
- Atomic/cancellation/threadprivate translators: `convertOmpAtomicRead`, `convertOmpAtomicWrite`, `convertOmpAtomicUpdate`, `convertOmpAtomicCapture`, `convertOmpAtomicCompare`, `convertOmpCancel`, `convertOmpCancellationPoint`, and `convertOmpThreadprivate`.
- Target/offload helpers begun here: declare-target conversion helpers, `MapInfosTy`, `MapInfoData`, `TargetDirectiveEnumTy`, `getSizeInBytes`, `convertClauseMapFlags`, `collectMapDataFromMapOperands`, member sorting/overlap helpers, `calculateBoundsOffset`, `checkIfPointerMap`, and `processIndividualMap`.

The local stack-frame classes `OpenMPAllocStackFrame` and `OpenMPLoopInfoStackFrame` extend `ModuleTranslation` state so nested callbacks can recover an alloca insertion point, deallocation blocks, and the current canonical loop information.

## Control Flow

The main control-flow pattern is callback-driven lowering through `llvm::OpenMPIRBuilder`. Each construct translator validates unsupported clauses, gathers LLVM operands from `LLVM::ModuleTranslation`, builds one or more callbacks that translate MLIR regions at OpenMPIRBuilder-selected insertion points, calls an OpenMPIRBuilder creation/apply method, handles any `llvm::Error`, and restores the returned insertion point into the shared LLVM IR builder.

Region conversion has two paths. `convertOmpOpRegions` creates LLVM basic blocks for each MLIR block, creates a continuation block, retargets the source terminator to the region entry, converts blocks in dominance order, replaces `omp.terminator` and `omp.yield` terminators with branches to the continuation, wires yielded values into PHIs, connects PHI nodes, and forgets temporary mappings. `inlineConvertOmpRegions` either inlines a single-block region into the current block or delegates to `convertOmpOpRegions`; this is used heavily for reduction/private init, copy, cleanup, and atomic update regions.

Reduction control flow is split into allocation, initialization, runtime reduction, and cleanup. Allocation uses `allocReductionVars` at an alloca insertion point, possibly using shared device memory in shared-device contexts. Initialization inlines `omp.declare_reduction` initializer regions into a dedicated `omp.reduction.init` block. Runtime combination uses OpenMPIRBuilder reduction callbacks generated from declare-reduction combiner, atomic, and data-pointer regions. Cleanup inlines cleanup regions and frees shared allocations when needed.

Private variable control flow is similar but follows `omp.private` regions. `allocatePrivateVars` splits the alloca block, allocates storage, and records LLVM private values. `initPrivateVars` inlines init regions and maps construct block arguments. `copyFirstPrivateVars` creates a copy block for firstprivate copy regions and optionally emits a barrier unless the operation is statically known to be inside a single-thread construct. `cleanupPrivateVars` inlines dealloc regions and releases OpenMP shared allocations.

Task and taskloop lowering creates explicit pre-task basic blocks for private init/copy work before calling OpenMPIRBuilder task APIs. Task bodies receive callbacks that remap private block arguments, translate the task region, run cleanup, and free a heap-allocated task context structure. Taskloop lowering additionally computes taskloop bounds, handles collapsed-loop trip counts, may duplicate the task context structure through a task duplication callback, and connects cancellation finalization branches.

Loop lowering depends on a separate `omp.loop_nest` conversion. `convertOmpLoopNest` builds canonical loops with OpenMPIRBuilder, optionally tiles and collapses them, then stores the resulting `CanonicalLoopInfo` on `OpenMPLoopInfoStackFrame` for wrapper operations such as `omp.wsloop`, `omp.simd`, and taskloop handling. `convertOmpWsloop` and `convertOmpSimd` translate their regions first, recover the current canonical loop, then apply worksharing or SIMD transformations. Linear clause handling injects additional loads/stores and, for worksharing loops, splits exit blocks to finalize only on the last logical iteration.

Atomic lowering chooses between direct OpenMPIRBuilder atomic helpers and custom pattern extraction. Read/write are direct. Update/capture inspect simple binary update regions to use `atomicrmw` where possible, otherwise pass a region-conversion callback for compare-exchange style lowering. Atomic compare parses ICmp/FCmp/select patterns, supports a special complex-number aggregate path by bitcasting aggregate values through aligned allocas, and otherwise calls `createAtomicCompare`.

The target/offload portion in this chunk is data-preparation only. It traces map operands and use-device clauses into parallel arrays of base pointers, pointers, sizes, map flags, names, mapper ops, device-pointer metadata, and declare-target/member flags. `processIndividualMap` then translates one `MapInfoData` entry into an OpenMPIRBuilder `MapInfosTy` entry, applying target-param, literal, member-of, pointer-and-object, and declare-target rules.

## State and Data Model

Persistent translation state lives mostly in `LLVM::ModuleTranslation` mappings from MLIR values, blocks, globals, and OpenMP loop handles to LLVM values, blocks, globals, and `CanonicalLoopInfo` objects. This chunk repeatedly maps region arguments just before converting callbacks and then forgets region mappings after temporary reuse.

`OpenMPAllocStackFrame` stores an alloca insertion point plus deallocation blocks for nested outlined constructs. `findAllocInsertPoints` either reuses a compatible stacked insertion point, creates a new entry continuation block if the current insertion point is the function entry, or falls back to the current function entry block. `OpenMPLoopInfoStackFrame` stores the currently translated collapsed canonical loop so loop-wrapper constructs can apply scheduling/SIMD/runtime transformations later.

`LinearClauseProcessor` owns vectors for original linear variables, precondition allocas, loop-body temporaries, steps, LLVM types, and finalization blocks. Its state spans setup before loop transformation, per-body updates, and final stores after last iteration or SIMD completion.

`PrivateVarsInfo` records construct block arguments, MLIR private variables, LLVM private allocations, and referenced `omp.private` declarations. Reduction state is carried through vectors of declare-reduction ops, private reduction variables, by-reference flags, reduction-variable maps, deferred stores, and owning callback functions.

`TaskContextStructManager` builds a heap-allocated LLVM struct for task/private values that must be captured before asynchronous task execution. It records member types, GEPs, and the struct pointer, and is reused for taskloop duplication.

`IteratorInfo` lowers `omp.iterator` bounds into i64 lower/upper/step/trip vectors plus a total trip count. It is reused for iterated affinity and dependency clauses by reconstructing physical iteration variables from a linear induction variable.

`MapInfoData` extends `OpenMPIRBuilder::MapInfosTy` with side arrays: declare-target status, member status, map/use-device origin, original LLVM value, source `omp.map_info` op, base LLVM type, and mapper op references. Correctness depends on these arrays staying index-aligned.

## Dependencies

This chunk depends on MLIR OpenMP, LLVM dialect, side-effect, data layout, symbol table, and module translation APIs. It also depends directly on LLVM IR construction (`IRBuilder`, `BasicBlock`, `PHINode`, `AllocaInst`, atomics, datalayout), `llvm::OpenMPIRBuilder`, OpenMP enum constants, offload entry management, virtual file system support for unique declare-target names, and target address-space utilities included at the top.

The code assumes OpenMP dialect verifiers and earlier lowering have established structural invariants: required symbol references resolve, region terminators have expected operands, loop wrappers contain loop nests, task depend/affinity iterated operands originate from `omp.iterator`, map operands originate from `omp.map_info`, and many clause arrays have matching lengths. Many violations are guarded by `assert` rather than recoverable diagnostics.

Cross-component dependencies include `OpenMPCommon.h` helpers such as `splitBB`, OpenMP dialect utility functions such as `opInSharedDeviceContext` and `allocaUsesRequireSharedMem`, `LLVM::createMappingInformation`, `LLVM::ModuleTranslation` lookup/map/forget APIs, and OpenMPIRBuilder runtime entry point generation. The target/offload helpers are designed to feed later `convertOmpTarget*` routines outside this chunk.

## Risks and Edge Cases

Error propagation is split between MLIR `LogicalResult` and LLVM `Error`. The custom `PreviouslyReportedError` prevents duplicate diagnostics, but callback code must consistently wrap already-emitted MLIR failures with it. A missed conversion path can either duplicate errors or lose useful detail.

Insertion-point management is fragile. Many helpers split blocks, remove and reinsert terminators, set insertion before terminators, and temporarily save/restore builder state. Incorrect restoration can put generated IR after a terminator, in the wrong outlined function, or at an alloca point from an unrelated function. `findAllocInsertPoints` has an explicit guard against reusing stacked insertion points across different outlined functions, but nested outlining remains a high-risk area.

Region mapping lifetime is critical. Inlined regions are intentionally forgotten so declarations can be reused for multiple variables. Failing to forget mappings can reuse stale LLVM values; forgetting too much can break later lookups. Atomic update/capture callbacks map the same MLIR block into OpenMPIRBuilder-generated blocks and therefore rely on the callback being structurally isolated.

Several paths use assertions for verifier-guaranteed invariants: reduction/byref array lengths, privatizer and mapper symbol lookup, loop/task wrapper shapes, `omp.yield` arity, block argument types, pointer assumptions, and current loop info presence. Malformed IR or frontend changes can become crashes rather than diagnostics.

Reduction and privatization support has multiple TODOs and compatibility paths. By-reference reductions still have a legacy allocation path when no alloc region exists. Some clauses are deliberately rejected in `checkImplementationStatus`, including many allocate/private/reduction variants on selected constructs, multi-dimensional num_threads/num_teams/thread_limit, task dependencies in unsupported places, target `ompx_bare`, target in-reduction, and dynamic groupprivate.

Task private capture is sensitive to lifetime. Values that read from mold are copied into a heap task context before scheduling; values that do not are allocated inside the task callback. The code contains special handling for Fortran character boxes passed by value. Mistakes in this split can create dangling stack captures, double cleanup, or type mismatches in outlined task functions.

Task dependencies and affinity with iterators allocate runtime arrays dynamically. Depend arrays are heap allocated and freed after `createTask`; iterator loops fill arrays by reconstructing physical IVs from a linear IV. The iterator trip-count formula assumes inclusive upper bounds and positive steps in `IteratorInfo`.

Loop transformations assume OpenMPIRBuilder canonical-loop semantics. `convertOmpLoopNest` explicitly notes a positive-step, signed-integer assumption. Collapsed taskloop bound prediction performs custom absolute/round-up math that must stay consistent with OpenMPIRBuilder's later collapse logic.

Linear clause handling rewrites LLVM users by substring matching basic-block names such as `omp.loop_nest.region`, `omp.ordered.region`, and `omp_region.finalize`. This is brittle if OpenMPIRBuilder block naming changes or if unrelated blocks contain matching substrings.

Atomic compare pattern extraction is complex. It pre-translates non-pattern ops only when operands are mapped, then materializes expected and desired values by lookup or a limited load fallback. Unsupported comparison predicates produce diagnostics, but unusual valid frontend patterns may fail extraction. The complex aggregate path creates integer cmpxchg over aggregate storage and manually emits a flush for release-like orderings.

Target map-data handling is index-heavy and flag-heavy. `MapInfoData` side arrays must stay synchronized, sizes depend on bounds and data layout, declare-target link/to handling may substitute reference pointers, and member/pointer/attach flags have multiple special cases. The chunk includes TODOs around nested record members, Fortran column-major assumptions, C++ frontend support, and map semantics for descriptors and pointer members.

## Unresolved Cross-Chunk References

- The actual `OpenMPDialectLLVMIRTranslationInterface` class and `convertOperation` dispatcher are after line 6179, so this chunk does not show which translators are selected for each op.
- Target/offload lowering is incomplete here. `processIndividualMap` is the last complete helper in the range; parent/member map combination, altered-by-capture handling, `genMapInfos`, `convertOmpTargetData`, `convertOmpDistribute`, `convertOmpTarget`, declare-target attribute emission, and groupprivate/allocate/free translation continue later.
- `mapParentWithMembers` begins after this chunk and is needed to understand how `getOverlappedMembers`, `getFirstOrLastMappedMemberPtr`, `calculateBoundsOffset`, and `processIndividualMap` are composed for aggregate/member mappings.
- Device argument accessor generation, kernel launch argument packing, target execution-mode handling, and target entry metadata are outside this range.
- The final registration functions that attach this translation to MLIR contexts are outside this range.


### chunk_31fdcd86f57b_0002 lines 6180-8942

# Chunk Research: chunk_31fdcd86f57b_0002

Source path: `sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenMP/OpenMPToLLVMIRTranslation.cpp`  
Line range: 6180-8942

## Scope

This chunk is the final large slice of the MLIR OpenMP dialect to LLVM IR translation implementation. It starts at the tail end of the individual map-info helper from the previous chunk, then covers host-side map-info assembly, user-defined mapper emission, target data/enter/exit/update lowering, distribute lowering, target-region lowering for host and device compilation, declare-target amendment, allocation/free operations, groupprivate lowering, the OpenMP dialect LLVM translation interface, and dialect registration.

The code is callback-heavy and delegates most low-level LLVM IR construction to `llvm::OpenMPIRBuilder`, while using `LLVM::ModuleTranslation` as the MLIR-to-LLVM value/function/global mapping state. The visible range contains both host-only paths guarded by `!Config.isTargetDevice()` and device-only paths guarded by `Config.isTargetDevice()`.

## APIs And Entry Points

- Map assembly helpers:
  - `mapParentWithMembers()` builds combined parent/member `MapInfosTy` entries, computes parent spans, handles partial maps, emits `MEMBER_OF` flags, preserves mapper-visible map flags, and optionally segments parent mappings around overlapped members.
  - `processMapWithMembersOf()` handles map clauses with member lists, including the special partial-map single-member fast path.
  - `createAlteredByCaptureMap()` rewrites `MapInfoData` pointers/base pointers according to `omp::VariableCaptureKind` for host-side kernel argument generation.
  - `genMapInfos()` is the central host-side map-info population routine used by target, target data, and user-defined mapper emission.
- Mapper APIs:
  - `getOrCreateUserDefinedMapperFunc()` looks up, registers, or emits LLVM functions for `omp.declare_mapper`.
  - `emitUserDefinedMapper()` converts a mapper region, collects nested map info, and calls `OpenMPIRBuilder::emitUserDefinedMapper()`.
- Directive conversion APIs:
  - `convertOmpTargetData()` lowers `omp.target_data`, `omp.target_enter_data`, `omp.target_exit_data`, and `omp.target_update`.
  - `convertOmpDistribute()` lowers `omp.distribute`, including the special case where a parent `omp.teams` reduction is captured by this distribute operation.
  - `convertOmpTarget()` lowers `omp.target`, builds kernel inputs, default/runtime launch attributes, dependencies, mapper callbacks, body callbacks, and device argument accessors.
- Target metadata and argument helpers:
  - `convertFlagsAttr()` lowers module-level `omp.flags`.
  - `getTargetEntryUniqueInfo()` computes target-entry identity from file/line and parent function name.
  - `handleDeclareTargetMapVar()` rewrites device-side uses of declare-target mapped globals to reference-pointer loads/substitutions.
  - `createDeviceArgumentAccessor()` materializes target kernel argument access on the device, including shared-memory allocation when required.
  - `extractHostEvalClauses()`, `castOrGetParentOfType()`, `extractConstInteger()`, `getTypeByteSize()`, `getReductionDataSize()`, `initTargetDefaultAttrs()`, and `initTargetRuntimeAttrs()` gather clause-derived launch attributes.
  - `getDynGroupprivateFallbackType()` maps MLIR fallback modifiers to LLVM OpenMP runtime enum values.
- Attribute and dialect interface APIs:
  - `convertDeclareTargetAttr()` registers declare-target globals and removes host-only wrapper functions from device modules.
  - `OpenMPDialectLLVMIRTranslationInterface` implements `convertOperation()` and `amendOperation()`, and owns an `ompAllocatedPtrs` map used to pair `omp.allocate_dir` with `omp.allocate_free`.
  - `registerOpenMPDialectTranslation(DialectRegistry&)` and `registerOpenMPDialectTranslation(MLIRContext&)` install the dialect translation interface.
- Memory and groupprivate lowering APIs:
  - `getOmpTargetAlloc()`, `getOmpTargetFree()`, `getAllocationSize()`, `convertTargetAllocMemOp()`, `convertTargetFreeMemOp()`, `convertAllocSharedMemOp()`, `convertFreeSharedMemOp()`, `convertAllocateDirOp()`, `convertAllocateFreeOp()`, and `convertOmpGroupprivate()`.
- Dispatch surface:
  - `OpenMPDialectLLVMIRTranslationInterface::convertOperation()` dispatches most OpenMP operations to helpers defined earlier in the file, no-ops structural/helper ops, lowers the helpers defined in this chunk, and reports unimplemented operations.
  - `OpenMPDialectLLVMIRTranslationInterface::amendOperation()` handles module/operation attributes including `omp.is_target_device`, `omp.is_gpu`, `omp.host_ir_filepath`, `omp.flags`, `omp.version`, `omp.declare_target`, `omp.requires`, and `omp.target_triples`.

## Control Flow

Map-info generation starts in `genMapInfos()`. It first calls `createAlteredByCaptureMap()` to adjust `MapInfoData` for capture semantics, then walks top-level map clauses. Member clauses are skipped until their parent is processed. Parent clauses with members route through `processMapWithMembersOf()`, which either lowers a single partial-map member as an ordinary target parameter or computes a runtime `memberOfFlag`, emits parent entries through `mapParentWithMembers()`, and emits each member through `processIndividualMap()` from the previous chunk.

`mapParentWithMembers()` always emits an initial base entry for the parent. For whole-parent maps, it may emit a second parent/member entry with `MEMBER_OF`, or split the parent into segments around overlapped members. Splitting is skipped for `target update`, `close`, and one-overlap cases. Partial maps derive their low/high address span from first and last mapped members instead of the parent pointer.

User-defined mapper flow is lazy and recursive-safe. `getOrCreateUserDefinedMapperFunc()` first checks `ModuleTranslation`, then the raw LLVM module to handle re-entrant mapper emission for recursive types, and only then calls `emitUserDefinedMapper()`. Mapper emission maps the mapper symbol value to the OpenMPIRBuilder-provided pointer PHI, converts the mapper region, collects map operands, generates nested map info, and forgets the mapper region mapping so it can be reprocessed.

`convertOmpTargetData()` uses a `TypeSwitch` to normalize four operation kinds into `ifCond`, `deviceID`, runtime function, map variables, use-device variables, and nowait state. It collects map data, supplies map-info and mapper callbacks to `OpenMPIRBuilder::createTargetData()`, and for `omp.target_data` also supplies a body callback. The body callback has separate `Priv`, `DupNoPriv`, and `NoPriv` paths to map `use_device_addr` and `use_device_ptr` block arguments either through device pointer info or through host fallback base pointers before inlining the data region.

`convertOmpDistribute()` optionally initializes reductions from an enclosing `omp.teams` when this distribute op captures the teams reduction. Its body callback pushes an allocation stack frame, allocates/initializes/copies private variables, converts the distribute region, applies a workshare loop unless the nested wrapper is already an `omp.wsloop`, cleans private variables, and after `createDistribute()` performs teams reduction cleanup if needed.

`convertOmpTarget()` is the main target-region control flow. It saves debug location for the outlined function, determines host/device and GPU modes, records map block arguments for privatized variables that need mapping, builds a target body callback, computes a unique target entry, collects map data, builds map-info and mapper callbacks, computes default and runtime kernel attributes, builds kernel inputs from non-constant host-evaluated operands and non-declare-target/non-member/non-attach map values, builds dependency data, and calls `OpenMPIRBuilder::createTarget()`. After target creation it frees dependency arrays and, in device compilation, rewrites declare-target map-variable uses in the outlined function.

`convertOperation()` first rejects host-only operations that appear in a device module outside a target region, then manages the loop-info stack for outer loop wrappers and taskloop context/wrapper exceptions. It uses a large `TypeSwitch` to dispatch to conversion helpers, including many helpers defined in earlier chunks. Structural operations such as `omp.yield`, `omp.terminator`, `omp.declare_mapper`, `omp.declare_reduction`, and map/bounds/private helper ops intentionally return success without direct lowering.

## State And Data Effects

- `combinedInfo` / `combinedInfos` vectors are appended in lock-step: base pointers, pointers, sizes, map types, names, device pointer kinds, and mapper operation pointers. Several helpers assume these vectors remain index-aligned.
- `MapInfoData` is mutated locally by `createAlteredByCaptureMap()`: `Pointers` and sometimes `BasePointers` are replaced with loads, GEPs, temporary allocas, or by-copy pointer values. This intentionally avoids modifying the global `ModuleTranslation` mapping.
- `ModuleTranslation` mappings are updated for mapper symbol values and blocks, target/data region block arguments, use-device block arguments, host-eval block arguments, allocator results, target allocation results, shared allocation results, and groupprivate results. Mapper emission also calls `forgetMapping()` on the mapper region after use.
- OpenMPIRBuilder config state is amended by attributes: target-device mode, GPU mode, target triples, `requires` flags, OpenMP module flags, offload metadata, and runtime global flags.
- `TargetDataInfo` and target kernel attribute structs carry mutable lowering state such as `HasMapper`, `HasNoWait`, `DevicePtrInfoMap`, launch thread/team bounds, execution flags, reduction data size, loop trip count, device ID, and dynamic groupprivate fallback.
- `convertDeclareTargetAttr()` mutates the LLVM module by deleting certain host-only wrapper functions in target-device modules, registering declare-target globals in OpenMP metadata, and creating device reference globals for link/non-`to` or unified-shared-memory cases.
- Device-side declare-target handling may convert constant users into instructions, insert loads before current users, and replace uses of original mapped values inside the outlined kernel function.
- Allocation conversion emits runtime calls and stores per-interface allocation state:
  - `omp.target_alloc_mem` lowers to `omp_target_alloc(size, device)` and maps the result as an `i64` pointer integer.
  - `omp.target_free_mem` lowers to `omp_target_free(ptr, device)` after `inttoptr`.
  - `omp.allocate_dir` emits `__kmpc_alloc` or aligned allocation and records returned pointers in `ompAllocatedPtrs`.
  - `omp.allocate_free` looks up those pointers and emits frees in reverse variable order.
  - `omp.alloc_shared_mem` and `omp.free_shared_mem` use OpenMPIRBuilder shared-memory allocation/free helpers.
- `convertOmpGroupprivate()` maps a symbol result to either a new target shared-address-space LLVM global on AMDGCN/NVPTX devices or the original global. Host allocation is currently warned and ignored.

## Dependencies

- Earlier chunk-local dependencies include `processIndividualMap()`, `collectMapDataFromMapOperands()`, `MapInfoData`, `MapInfosTy`, `checkIfPointerMap()`, `calculateBoundsOffset()`, `getMapDataMemberIdx()`, `getFirstOrLastMappedMemberPtr()`, `getOverlappedMembers()`, `sortMapIndices()`, `findAllocInsertPoints()`, `handleError()`, `inlineConvertOmpRegions()`, `convertOmpOpRegions()`, private-variable helpers, reduction helpers, dependency builders, declare-target classification helpers, and allocator type lookup helpers.
- Most IR construction is delegated to LLVM OpenMPIRBuilder APIs: `createTargetData()`, `createTarget()`, `createDistribute()`, `emitUserDefinedMapper()`, `getMemberOfFlag()`, `setCorrectMemberOfFlag()`, `createMappingInformation()`, `createBarrier()`, `createFlush()`, `createTaskyield()`, target-entry metadata helpers, target global registration, declare-target reference creation, OpenMP allocator/free helpers, shared-memory helpers, and canonical-loop trip-count calculation.
- MLIR operation interfaces and dialect APIs are central: `omp::TargetOp`, target data/enter/exit/update ops, `omp::DistributeOp`, `omp::DeclareMapperOp`, `omp::DeclareMapperInfoOp`, `omp::DeclareTargetAttr`, `omp::FlagsAttr`, `omp::BlockArgOpenMPOpInterface`, `omp::OffloadModuleInterface`, `omp::PrivateClauseOp`, `LLVM::GlobalOp`, `LLVM::LLVMFuncOp`, `LLVM::ConstantOp`, `FunctionOpInterface`, `SymbolTable`, `DataLayout`, and the LLVM dialect translation interface.
- LLVM IR and support dependencies include `llvm::IRBuilderBase`, `llvm::Function`, `llvm::Value`, `llvm::Argument`, `llvm::BasicBlock`, `llvm::OpenMPIRBuilderConfig`, `llvm::TargetRegionEntryInfo`, `llvm::omp::*` mapping/runtime enums, `llvm::Triple`, NVPTX/AMDGPU address-space constants, `llvm::MDBuilder`, `llvm::DataLayout`, `llvm::Expected`, and `llvm::Error`.
- `convertOperation()` dispatches to many helpers defined outside this chunk, including parallel, masked, master, critical, ordered, workshare loop, SIMD, atomic, cancellation, sections, scope, single, teams, task, taskloop, taskgroup, taskwait, threadprivate, loop nest, canonical loop, unroll, tile, and fuse conversion routines.

## Risks And Invariants

- Host-only map-info helpers assert non-target-device mode. Calling `genMapInfos()`, mapper emission, or target-data lowering in device mode would violate assumptions about runtime map arrays and host-side argument preparation.
- The `MapInfosTy` vectors must stay exactly aligned. Any append path that forgets one vector, including the implicit dynamic-pointer entry in `convertOmpTarget()`, can corrupt runtime map descriptors.
- Parent/member mapping is sensitive to map flags and pointer arithmetic. Incorrect preservation of `TO`, `FROM`, `ALWAYS`, `CLOSE`, `PRESENT`, `OMPX_HOLD`, `IMPLICIT`, `RETURN_PARAM`, or `TARGET_PARAM` changes runtime copy, mapper, and kernel-argument behavior.
- Segmenting overlapped parent members assumes sorted member indices and valid address ordering. Ref-pointee maps need special type handling because `BaseType` may describe the pointer storage rather than the member object.
- Mapper recursion handling depends on registering an existing LLVM function if it appears before `ModuleTranslation` knows about it. Removing that path can break recursive user-defined mapper emission.
- Several callbacks capture mutable `combinedInfo`/`combinedInfos` by reference. Reuse across callback invocations relies on OpenMPIRBuilder calling conventions and on mapper callbacks indexing into the same generated map-info arrays.
- `convertOmpTargetData()` has different region-generation paths depending on `DevicePtrInfoMap`. Missing use-device mappings in host fallback mode would produce later `lookupValue` failures.
- Target launch attributes distinguish compile-time defaults from host runtime values. `initTargetDefaultAttrs()` must run before outlined function creation; `initTargetRuntimeAttrs()` is host-only and must run after body generation has made host-eval values available.
- `initTargetRuntimeAttrs()` multiplies collapsed loop trip counts with `HasNUW=true`; the code explicitly notes overflow is not diagnosed.
- Kernel input construction deliberately skips declare-target values, attach maps, and member maps. The TODO notes unresolved behavior for explicitly passed members used in the target region.
- Device argument accessor lowering assumes every input has a matching map-info entry and block argument; unsupported `This` and `VLAType` capture kinds assert rather than reporting a recoverable MLIR error.
- Declare-target device rewriting walks and mutates LLVM users. It snapshots users first to avoid iterator invalidation and restricts replacements to the outlined function; mistakes here can rewrite host/global uses incorrectly or miss constant-expression users.
- `convertDeclareTargetAttr()` deletes LLVM functions and clears the builder insertion point. Any caller assuming the previous insertion point survives attribute amendment would be unsafe.
- `ompAllocatedPtrs` is interface-instance mutable state keyed only by MLIR `Value`. `omp.allocate_free` must be translated after the matching `omp.allocate_dir` in the same translation interface lifetime; otherwise it emits an error.
- `convertOmpGroupprivate()` only supports shared address spaces for AMDGCN and NVPTX target triples. Other device targets fail explicitly, and host groupprivate allocation is currently a warning plus original-global fallback.
- `convertOperation()` pushes loop-info stack frames before dispatch and pops only after the `TypeSwitch` completes. If future changes introduce early returns between push and pop, stack balance can break.

## Unresolved Cross-Chunk References

- Line 6180 closes logic from the previous chunk, likely the end of `processIndividualMap()`. The full individual-map flag, size, mapper, and pointer behavior must be read from the preceding chunk.
- Definitions for `MapInfoData`, `MapInfosTy`, map collection, map-member helpers, bound-offset calculation, private-variable lifecycle, reductions, dependency building, declare-target classification, and most operation conversion helpers are outside this range.
- Many operations dispatched by `convertOperation()` are only referenced here. Their real lowering behavior is defined earlier in the same source file and must be merged from other chunk reports.
- The exact semantics of `OpenMPIRBuilder::createTarget()`, `createTargetData()`, `emitUserDefinedMapper()`, mapper callbacks, dynamic groupprivate arguments, and target kernel attribute structs are external to this file in LLVM support libraries.
- The MLIR passes that create `MapInfoOp` shapes, host-eval operands, mapped private variables, `private_maps`, and target wrapper functions are outside this chunk. Several invariants in this code depend on those passes having prepared consistent operands and block arguments.
- Runtime ABI details for `omp_target_alloc`, `omp_target_free`, target data mapper runtime functions, `__kmpc_alloc`, `__kmpc_free`, and OpenMP offload mapping flags are referenced but not defined locally.
- Device-specific shared-memory behavior depends on AMDGCN/NVPTX address-space definitions and OpenMPIRBuilder shared allocation helpers outside this chunk.

