# Research: sources/llvm-project/polly/lib/Analysis/ScopBuilder.cpp

## Purpose

`ScopBuilder.cpp` turns a region accepted by Polly's SCoP detection into a concrete `Scop` model. It constructs statement domains, schedules, memory accesses, scalar dependences, invariant-load metadata, assumptions, alias checks, and final profitability/feasibility state. In the pipeline, this file sits after `ScopDetection` has identified a candidate and before later Polly transformations/code generation consume the polyhedral representation.

The file is intentionally broad: it bridges LLVM IR facts (`Region`, `LoopInfo`, `ScalarEvolution`, `DominatorTree`, `AAResults`, `AssumptionCache`) with ISL objects (`isl::set`, `isl::map`, `isl::schedule`) and Polly data structures (`Scop`, `ScopStmt`, `MemoryAccess`, `ScopArrayInfo`, invariant equivalence classes).

## Important APIs and Data Structures

- `ScopBuilder::ScopBuilder(...)` is the public construction entry. It emits optimization remarks, calls `buildScop`, updates `ScopFound`, `RichScopFound`, and `InfeasibleScops`, and clears the `scop` on infeasible runtime context.
- `ScopBuilder::buildScop(Region &R, AssumptionCache &AC)` is the orchestration method. It creates the `Scop`, builds statements/accesses/domains/schedules, applies assumptions and runtime checks, hoists invariant loads, simplifies the result, and verifies scalar-use modeling in debug builds.
- Domain construction APIs include `buildDomains`, `buildDomainsWithBranchConstraints`, `propagateDomainConstraints`, `propagateInvalidStmtDomains`, `addLoopBoundsToHeaderDomain`, `adjustDomainDimensions`, `buildConditionSets`, and `getPredecessorDomainConstraints`.
- Statement construction APIs include `buildStmts`, `buildSequentialBlockStmts`, `buildEqivClassBlockStmts`, and statement naming helpers. Statement granularity is controlled by `-polly-stmt-granularity` with basic-block, scalar-independence, and store-splitting modes.
- Access construction APIs include `buildAccessFunctions`, `buildAccessFunctions(ScopStmt *, BasicBlock &, Region *)`, `buildMemoryAccess`, `buildAccessSingleDim`, `buildAccessMultiDimFixed`, `buildAccessMultiDimParam`, `buildAccessMemIntrinsic`, `buildAccessCallInst`, `addArrayAccess`, and `addMemoryAccess`.
- Scalar modeling APIs include `ensureValueRead`, `ensureValueWrite`, `buildScalarDependences`, `buildPHIAccesses`, `ensurePHIWrite`, and `addPHIReadAccess`.
- Invariant-load APIs include `buildInvariantEquivalenceClasses`, `hoistInvariantLoads`, `getNonHoistableCtx`, `canAlwaysBeHoisted`, `addInvariantLoads`, `canonicalizeDynamicBasePtrs`, and `verifyInvariantLoads`.
- Alias-check APIs include `buildAliasChecks`, `buildAliasGroupsForAccesses`, `buildAliasGroups`, `buildAliasGroup`, `calculateMinMaxAccess`, and `splitAliasGroupsByDomain`.
- Reduction APIs include `checkForReductions`, `getReductionType`, `combineReductionType`, `hasIntersectingAccesses`, and `checkCandidatePairAccesses`.
- Central data structures are `std::unique_ptr<Scop> scop`, `ScopStmt`, `MemoryAccess`, `InvariantEquivClassTy`, `AliasGroupTy`, `AliasGroupVectorTy`, `DenseMap<BasicBlock *, isl::set>` invalid-domain maps, `RecordedAssumptions`, and ISL sets/maps/schedules.

## Control Flow

The constructor records source locations for the candidate region, emits `ScopEntry`, calls `buildScop`, prints debug output, then either dismisses the model if the runtime context is infeasible or records a successful SCoP.

`buildScop` runs a staged build:

1. Create `Scop::makeScop` from the region and detection context.
2. Build `ScopStmt` objects from basic blocks and non-affine subregions.
3. Materialize memory accesses for required invariant loads before ordinary access construction.
4. Build memory, scalar, PHI, escaping-value, global-read, and invariant-equivalence metadata.
5. Build statement domains and invalid domains, including branch constraints, loop bounds, error-block restrictions, and user `llvm.assume` constraints.
6. Remove statements outside the domain and abort if the SCoP is empty.
7. Initialize each statement domain, surrounding-loop list, access relation, and optional reduction markers.
8. Check feasible runtime context and profitability.
9. Build the schedule tree by walking region nodes and nesting loop dimensions.
10. Finalize access dimensionality, relation folding, and inbounds assumptions.
11. Align parameters, apply `-polly-context`, add recorded assumptions, simplify contexts, and build runtime alias checks.
12. Hoist invariant loads, canonicalize dynamic base pointers, verify invariant loads, simplify again, and run debug-only use verification.

Domain propagation is split into forward and backward-like phases. `buildDomainsWithBranchConstraints` starts from the region entry and pushes condition sets to successors while skipping backedges. `propagateDomainConstraints` later intersects each domain with the union of predecessor domains and adds loop bounds to loop headers. `propagateInvalidStmtDomains` separately tracks domains that only reach error blocks and records `ERRORBLOCK` restrictions.

Access construction tries specialized forms in order: memory intrinsics, calls with known memory effects, fixed multidimensional GEPs, delinearized multidimensional accesses, then single-dimensional fallback. The fallback downgrades non-affine writes to `MAY_WRITE`, which keeps the SCoP conservatively modelable.

Schedule construction uses reverse postorder plus a loop stack. It sequences statements at the current loop level, inserts partial schedules for completed loop dimensions, preserves disable-transform loop metadata with ISL marks, then folds nested schedules into parent schedules.

## Dependencies

This file depends on Polly headers for SCoP state, detection, options, ISL helpers, SCEV validation, helper routines, and virtual-use classification. It also depends heavily on LLVM analyses and IR classes: `AliasAnalysis`, `AssumptionCache`, `Delinearization`, `Loads`, `LoopInfo`, `OptimizationRemarkEmitter`, `RegionInfo`, `ScalarEvolution`, `DominatorTree`, instructions, debug locations, and data layout.

Important global options and flags include `ModelReadOnlyScalars`, `PollyInvariantLoadHoisting`, `PollyDelinearize`, `PollyUseRuntimeAliasChecks`, `PollyAllowDereferenceOfAllFunctionParams`, `PollyIgnoreInbounds`, `DetectReductions`, `DisableMultiplicativeReductions`, `UserContextStr`, alias-check limits, and statement granularity.

The builder also relies on detection results through `ScopDetection`: region validity context, required invariant loads, boxed/non-affine regions, error-block classification, and unique IDs. ISL complexity is bounded through disjunct limits and `IslMaxOperationsGuard` around alias group construction.

## Integration Points

- Consumes `ScopDetection::DetectionContext` and `ScopDetection::isErrorBlock` information from the detection pass.
- Produces a populated `Scop` for downstream Polly analysis, optimization, scheduling, and code generation.
- Emits optimization remarks (`ScopEntry`, `ScopEnd`, `PossibleAlias`, user-assumption remarks) through `OptimizationRemarkEmitter`.
- Feeds runtime checks by recording assumptions (`INFINITELOOP`, `ERRORBLOCK`, `INBOUNDS`, `INVARIANTLOAD`, alias groups) into the `Scop`.
- Uses `AssumptionCache` to translate user assumptions into context constraints.
- Uses `AAResults` and `AliasSetTracker` to create min/max alias-check groups consumed by later code-versioning logic.
- Uses `VirtualUse` to align scalar access modeling with later code generation expectations.

## Risks

- Domain dimensionality must match loop-depth transitions exactly. Mistakes in `adjustDomainDimensions` or predecessor propagation can create unsound domains or dropped constraints.
- ISL set complexity can explode from branch disjunctions, invalid-domain propagation, invariant-load contexts, and alias min/max computation. Several hard limits cause SCoP invalidation rather than slow compilation.
- Error-block speculation is subtle. The builder empties domains for error blocks and records invalid domains; incorrect propagation could hoist loads or generate code under unsafe conditions.
- Invariant-load hoisting depends on alias/write contexts, dereferenceability, base-pointer availability, and invalid contexts. Over-approximating hoistability can introduce speculative invalid loads; under-approximating loses optimization.
- Non-affine subregions and boxed loops intentionally overapproximate behavior. Scalar/PHI modeling around their exits is conservative but easy to break.
- Statement splitting by scalar independence uses equivalence classes and ordered-instruction merging; missed ordered dependencies could reorder side effects, while excessive merging reduces optimization.
- Alias runtime checks only work for affine accesses and bounded min/max ranges. Non-affine accesses or too many arrays/parameters invalidate the SCoP.
- Reduction detection is local to a `ScopStmt` and depends on data-flow through modeled instructions; unusual uses, indirect accesses, or external users invalidate candidates.

## Test and Build Signals

- Useful unit/regression signals are Polly `opt` tests that check `-passes=print<polly-detect>` and later SCoP dumps for domain, schedule, access, assumption, invariant-load, alias-check, and reduction output.
- The options in this file expose targeted coverage: `-polly-stmt-granularity`, `-polly-analysis-computeout`, `-polly-context`, `-polly-detect-reductions`, `-polly-disable-multiplicative-reductions`, `-polly-invariant-load-hoisting`, `-polly-use-runtime-alias-checks`, and alias-check limit flags.
- Debug builds should exercise the `verifyUses` assertions after SCoP construction.
- Optimization remarks are an external signal: successful construction emits `ScopEntry`/`ScopEnd`; dismissed construction emits `SCoP ends here but was dismissed`.
- Edge-case tests should include non-affine regions, error blocks, invariant loads, PHIs at exits, full/partial loop regions, memory intrinsics, mod/ref calls, delinearized arrays, inbounds assumptions, and alias groups that hit complexity limits.
