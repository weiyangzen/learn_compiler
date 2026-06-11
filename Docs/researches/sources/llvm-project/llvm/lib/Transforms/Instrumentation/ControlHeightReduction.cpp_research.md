# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/ControlHeightReduction.cpp

Source group: `group-006665-8064bb0cfdf7`
Grouped report: `Docs/researches/groups/group-006665-8064bb0cfdf7_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/ControlHeightReduction.cpp`

Purpose: implements LLVM’s CHR pass, which reduces control-flow height on hot/profile-biased paths by merging multiple biased branches/selects into one speculative guard, cloning the affected region into hot/original and cold/unoptimized paths, and constant-folding the hot path.

Important symbols/configuration:
- `DisableCHR`, `ForceCHR`, `CHRBiasThreshold`, `CHRMergeThreshold`, `CHRDupThreshsold`, `CHRModuleList`, `CHRFunctionList`: hidden CLI knobs controlling enablement, bias cutoff, minimum merge count, clone cap, and file-based filtering.
- `parseCHRFilterFiles()`: populates `CHRModules`/`CHRFunctions`; exits the process on file read failure.
- `CHRStats`: tracks total candidate branches/selects and static/profile-weighted reductions.
- `RegInfo`: per-region summary with `HasBranch` and biased `SelectInst`s.
- `CHRScope`: core tree structure for adjacent/nested regions, storing `RegInfos`, `Subs`, `BranchInsertPoint`, bias sets, `CHRRegions`, and per-region `HoistStopMap`.
- `CHR`: pass engine. Pipeline in `run()` is `findScopes -> splitScopes -> classifyBiasedScopes -> filterScopes -> setCHRRegions -> sortScopes -> transformScopes`.
- `ControlHeightReductionPass::run(...)`: new-PM function pass entry; requires `ProfileSummaryAnalysis`, `BlockFrequencyAnalysis`, `DominatorTreeAnalysis`, `RegionInfoAnalysis`, and `OptimizationRemarkEmitterAnalysis`.

Dependencies and mechanics:
- Region-based analysis is central: `RegionInfo` drives scope discovery and adjacency logic (`appendable`, `split`, recursive `findScopes`).
- Profile metadata drives bias classification via `extractBranchProbabilities`, `checkBiasedBranch`, `checkBiasedSelect`, and `ProfileSummaryInfo::isFunctionEntryHot`.
- Dominance/speculation checks gate legality: `isHoistable`, `checkHoistValue`, `getBaseValues`, `hoistValue`.
- Transformation uses `SplitBlock`, `CloneBasicBlock`, `RemapInstruction`, PHI repair, branch weight metadata, and `freeze`/logical-and composition in `addToMergedCondition`.

Integration role:
- This is an instrumentation/PGO-guided IR transform, not a frontend feature. It rewrites hot conditional regions after profile data is available and reports optimization remarks for both wins and misses.
- It preserves nothing on change (`PreservedAnalyses::none()`), reflecting CFG and IR mutation.

Risks / sharp edges visible here:
- Legality is conservative: skips loops, address-taken blocks, coroutine `coro_id`, convergent calls, and `cannotDuplicate()` calls. Missing these guards would miscompile cloned CFG.
- The transform depends heavily on dominance and region invariants; many `assert`s encode required structure rather than recovering gracefully.
- `CHRDupThreshsold` limits repeated cloning, but deep/nested scopes can still increase code size.
- `parseCHRFilterFiles()` uses `std::exit(1)` on configuration errors, which is operationally blunt for a compiler pass.
- Hoisting is speculative and only allows a narrow instruction set plus `isSafeToSpeculativelyExecute`; unsupported but semantically safe expressions may block optimization.
- `insertTrivialPHIs()` rewrites outside users and removes lifetime markers around dynamic allocas; this is correctness-sensitive and worth tracing carefully.

Study notes:
- Best entrypoints for reading are `CHR::run()`, then `findScope()`, `splitScope()`, and `transformScopes(CHRScope*, ...)`.
- The pass’s key idea is: find chains of biased conditionals that share hoistable/common condition inputs, hoist those inputs to one pre-entry block, clone the region, guard with one merged condition, and fold individual hot-path branches/selects to constants.
- `addToMergedCondition()` is the semantic center: it normalizes false-biased conditions, freezes poison-prone values, and builds the merged predicate with logical `and`.
