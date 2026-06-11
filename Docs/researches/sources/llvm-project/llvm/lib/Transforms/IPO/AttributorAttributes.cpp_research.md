# Research: sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp/chunk-adff8c34eab7-00001-of-00002_research.md` |
| 2 | 262144-520972 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp/chunk-adff8c34eab7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-adff8c34eab7-00001-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp`

This chunk implements a large set of LLVM Attributor abstract attributes and shared helpers used to infer, propagate, and manifest IR attributes interprocedurally. It is part of IPO Attributor deduction and operates over `IRPosition`s such as functions, arguments, call sites, returned values, and floating values.

Important configuration and instrumentation:
- Hidden command-line options:
  - `-attributor-manifest-internal` enables internal string attributes such as `"no-capture-maybe-returned"`.
  - `-max-heap-to-stack-size` controls heap-to-stack conversion size threshold.
  - `-attributor-max-potential-values` and `-attributor-max-potential-values-iterations` tune potential value tracking.
- Statistics include abstract attribute creation, indirect call promotion, and many per-attribute manifestation counters via `STATS_DECLTRACK_*`.

Core helper patterns:
- Generic propagation templates:
  - `AAReturnedFromReturnedValues` clamps return-position state from all returned values.
  - `AAArgumentFromCallSiteArguments` clamps argument state from all call-site arguments.
  - `AACalleeToCallSite` propagates callee function/return state to call-site positions.
- `followUsesInMBEC` reasons about uses in must-be-executed contexts, including limited conditional-branch path merging.
- Offset helpers such as `stripAndAccumulateOffsets`, `getMinimalBaseOfPointer`, and `constructPointer` support pointer/range reasoning.
- `ReachabilityQueryInfo` and `CachedReachabilityAA` provide cached intra/inter reachability query infrastructure.

Major visible attributes and roles:
- `AAPointerInfo` tracks memory accesses to a pointer by offset ranges. It records reads, writes, assumptions, remote/local instructions, returned offsets, and supports interference queries with threading, dominance, execution-domain, kernel-lifetime, and reachability reasoning.
- `AANoUnwind`, `AANoSync`, `AANoFree`, `AANoRecurse`, `AANonConvergent`, `AAWillReturn`, `AANoReturn`, and `AAMustProgress` infer function/call-site control and side-effect properties from contained instructions and callees.
- `AANonNull`, `AADereferenceable`, and `AAAlign` infer pointer facts from IR attributes, known value tracking, memory uses, assumptions, and must-be-executed contexts.
- `AANoAlias` reasons about alloca/null/byval/noalias facts, call-site noalias preservation, capture behavior, alias analysis, and memory behavior.
- `AAIsDead` computes dead functions, blocks, edges, instructions, arguments, call-site args, returns, stores, and fences. Manifestation deletes dead IR or rewrites uses to `undef`.
- `AAUndefinedBehavior` identifies instructions known or assumed to cause UB, especially null memory accesses, undef branch conditions, and `nonnull`/`noundef` violations.
- `AAInstanceInfo` tracks values assumed dynamically unique for analysis.
- `AANoCapture` tracks capture in memory, integer state, and returns, integrating IR `captures` attributes and use traversal.
- `AAValueSimplify` provides simplification candidates and manifests replacements, including reproducing instructions at valid insertion points when needed.
- `AAHeapToStackFunction` begins heap-to-stack conversion logic for removable allocations and frees; this chunk ends mid-`manifest`.

Dependencies are broad LLVM IR, analysis, and transform utilities: Attributor APIs, AliasAnalysis, AssumptionCache, CaptureTracking, CycleAnalysis, LazyValueInfo, ScalarEvolution, TargetTransformInfo, ValueTracking, IR instruction/type classes, intrinsics for AMDGPU/NVPTX, BasicBlockUtils, Local, ValueMapper, and allocator-backed Attributor state.

Integration role:
- This file is the concrete implementation layer for many abstract attributes declared in `Attributor.h`.
- It uses Attributor query APIs such as `getAAFor`, `lookupAAFor`, `checkForAllUses`, `checkForAllReturnedValues`, `checkForAllCallSites`, `checkForAllInstructions`, and `hasAssumedIRAttr`.
- Manifest methods directly schedule IR changes through Attributor mechanisms like `deleteAfterManifest`, `changeUseAfterManifest`, `manifestAttrs`, `removeAttrs`, `registerFunctionSignatureRewrite`, and `changeToUnreachableAfterManifest`.

Risks and sharp edges:
- Many deductions depend on assumed information and must correctly record dependencies; missing dependencies could make fixed-point results unsound.
- Pointer offset/range tracking uses conservative unknown states, but PHI/loop handling is explicitly limited.
- Threading and GPU execution-domain reasoning is complex; several paths conservatively bail out when synchronization cannot be ignored.
- Reachability caching depends on stable exclusion-set uniquing and liveness invalidation.
- Manifestation mutates IR aggressively, so correctness depends on preserving valid dominance, insertion points, musttail constraints, and ABI-relevant attributes.
- Several comments mark incomplete precision or TODOs around recursive branches, call-site-specific value/liveness, noalias synchronization, debug-info salvage, and target-specific alignment handling.

Study notes:
- Start with the three generic propagation templates; many later attributes are thin specializations of those patterns.
- `AAPointerInfo` is central for memory reasoning and worth reading with its `Access`, `RangeTy`, and `OffsetInfo` definitions from headers.
- `AAIsDeadFunction::updateImpl` is a compact example of Attributor fixed-point liveness propagation through CFG successors.
- `AANoCaptureImpl::updateImpl` shows the bit-state style used by many attributes: build a temporary state from facts, intersect assumptions, then clamp or pessimize.
- This is only the first chunk; heap-to-stack manifestation and later attributes are incomplete here.

### Chunk 2: `chunk-adff8c34eab7-00002-of-00002`

## `sources/llvm-project/llvm/lib/Transforms/IPO/AttributorAttributes.cpp` chunk

**Purpose:** This chunk implements many LLVM Attributor abstract attributes used by interprocedural optimization: heap-to-stack conversion, pointer privatization, memory behavior/location inference, value/range simplification, call-edge discovery, indirect-call specialization, address-space refinement, invariant-load tagging, and allocation-size shrinking. It is a dense implementation layer for deriving facts, recording Attributor dependencies, and manifesting those facts back into IR.

**Important symbols and behavior:**
- `AAHeapToStackFunction::updateImpl` validates malloc-like allocations for stack promotion using allocation size/alignment, use tracking, matching free calls, liveness, loop placement, `MustBeExecutedContextExplorer`, `TargetLibraryInfo`, and `LoopInfo`.
- `AAPrivatizablePtr*` identifies pointer arguments/call-site arguments that can be replaced by scalar/function-argument values. It checks byval, alloca-backed values, ABI compatibility via `TargetTransformInfo`, callback/direct-call compatibility, then registers function signature rewrites.
- `AAMemoryBehavior*` derives `readnone`, `readonly`, and `writeonly`, using instruction memory effects, call-site argument behavior, and function/call-site propagation.
- `AAMemoryLocation*` derives memory location restrictions such as no local/global/argument/inaccessible/malloced/unknown memory access. It records concrete `AccessInfo` entries for later queries.
- `AADenormalFPMathFunction` propagates denormal FP environment from callers and manifests `denormal-fp-math` attributes.
- `AAValueConstantRange*` computes integer `ConstantRange` facts using SCEV, LazyValueInfo, constants, binary ops, casts, compares, PHIs/selects, and manifests `range` metadata/attributes when better than existing facts.
- `AAPotentialConstantValues*` tracks finite sets of possible integer constants, including careful handling of `undef`, integer casts, comparisons, selects, PHIs, loads, and binary operators.
- `AAPotentialValues*` tracks possible LLVM values and simplifications across scopes, including load-origin analysis, PHI/select recursion, returned-value propagation, and manifest-time value replacement.
- `AANoUndef*` and `AANoFPClass*` infer and manifest `noundef` / `nofpclass`-related facts, consulting simplification, known FP class analysis, and must-be-executed-context use following.
- `AACallEdges*` builds optimistic call-edge sets for call sites/functions, including callback uses, indirect-call AA integration, and inline asm handling.
- `AAInterFnReachabilityFunction` answers whether an instruction may reach a target function through call edges and intra-function reachability.
- `AAUnderlyingObjects*` tracks underlying pointer objects in intra/interprocedural scopes, looking through simplifications, PHIs, selects, allocas, globals, and nested underlying-object AAs.
- `AAGlobalValueInfoFloating` tracks transitive uses of a global value and filters acceptable comparisons, returns, direct calls, and IPO-amendable argument forwarding.
- `AAIndirectCallInfoCallSite` specializes or eliminates indirect calls using `!callees` metadata, closed-world module info, simplified callee values, `AAGlobalValueInfo`, `noundef` checks, promotion legality, fallback indirect calls, and metadata repair.
- `AAInvariantLoadPointer*` determines whether loads through a pointer can be tagged `!invariant.load`, relying on noalias, readonly/noeffect, underlying-object invariance, callable calling convention constraints, and intrinsic behavior.
- `AAAddressSpace*` infers non-flat address spaces for pointer values and rewrites memory instruction operands with original values or `addrspacecast`.
- `AANoAliasAddrSpace*` derives `!noalias.addrspace` metadata ranges for flat-address-space pointers that cannot alias specific non-flat address spaces.
- `AAAllocationInfo*` currently handles shrinking `alloca` size using `AAPointerInfo` offset-bin data, no-capture facts, and allocation-size replacement with `i8` alloca.
- The final macro block registers concrete `createForPosition` factories for each AA kind and declares static `ID` fields.

**Dependencies:** This code depends heavily on LLVM IR classes (`Instruction`, `CallBase`, `AllocaInst`, `PHINode`, `LoadInst`, `StoreInst`, `Function`, `Argument`), analyses (`LoopInfo`, `ScalarEvolution`, `LazyValueInfo`, `DominatorTree`, `AssumptionCache`, `TargetIRAnalysis`, `CycleAnalysis`), Attributor infrastructure (`IRPosition`, `AbstractAttribute`, dependency classes, manifest/change APIs), and utility abstractions such as `ConstantRange`, `MemoryEffects`, `DataLayout`, `ObjectSizeOffsetEvaluator`, `AbstractCallSite`, and `SmallSetVector`.

**Integration role:** The chunk is a central Attributor attribute implementation registry. Each AA computes a conservative lattice state, records dependencies on other AAs or analyses, and optionally manifests facts as IR attributes, metadata, call rewrites, value replacements, allocas, or control-flow changes. The factory macros connect IR position kinds to concrete implementation classes, so Attributor can instantiate the right attribute for functions, arguments, returns, call sites, and floating values.

**Risks and sharp edges:**
- Many paths intentionally fall back to pessimistic fixpoints when information is missing; precision depends strongly on other AAs being available and valid.
- Several TODOs mark incomplete support: malloc allocation-size shrinking, multi-bin pointer info, richer privatizable type mapping, atomics/side effects, more precise memory locations, and signature rewrites for address-space/allocation cases.
- Manifesting transformations mutate IR substantially: indirect-call specialization splits blocks, heap-to-stack replaces calls with allocas, privatization rewrites signatures, and allocation info replaces allocas. Incorrect preconditions can produce invalid IR or ABI mismatches.
- Value/range reasoning has explicit cycle and iteration limits; recursive or widening cases may conservatively give up.
- Address-space and noalias-address-space logic assumes a known flat address space and target support for volatile variants.
- Several comments mention conservative workarounds for CGSCC/module scope, internal-linkage handling, and call-site knowledge; these are important for avoiding unsound IPO changes.

**Study notes:**
- Read this chunk by attribute family, not linearly. Each family follows the pattern: state initialization, `updateImpl`, optional `manifest`, statistics, and concrete subclasses by `IRPosition`.
- The Attributor model is optimistic but must become conservative when required information is missing; watch for `indicatePessimisticFixpoint`, `indicateOptimisticFixpoint`, `recordDependence`, and `DepClassTy`.
- Manifest methods are where analysis becomes transformation. These are the highest-risk sections for correctness.
- The factory macro section is a useful map of which AAs are valid for which IR positions.
