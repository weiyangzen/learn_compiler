# Research: sources/llvm-project/polly/lib/CodeGen/CodeGeneration.cpp

## Purpose

`CodeGeneration.cpp` is the outer orchestration layer that turns a `Scop` and its ISL AST into optimized LLVM IR. It builds the runtime-checked optimized path, delegates AST node lowering to `IslNodeBuilder`, handles failure fallback to the original SCoP, repairs analysis structures, and optionally verifies generated functions.

The file implements the public entry point `polly::runCodeGeneration(Scop &, RegionInfo &, IslAstInfo &)`.

## Important APIs and Data Structures

- `runCodeGeneration()` is the exported Polly codegen entry point for a single SCoP.
- `generateCode()` contains the full codegen sequence and returns whether it modified/generated code successfully.
- `markBlockUnreachable()` replaces a block terminator with `unreachable`, used when invariant-load preloading fails and the optimized path must be disabled.
- `verifyGeneratedFunction()` runs LLVM verifier conditionally under `-polly-codegen-verify` and dumps the SCoP, AST, and function on failure.
- `fixRegionInfo()` assigns generated blocks to the SCoP parent region to keep `RegionInfo` verification sane.
- `removeLifetimeMarkers()` erases lifetime intrinsics in the original region to avoid inconsistent lifetime marker paths after versioning.

Command-line/statistic hooks include `polly-codegen-verify`, `polly-codegen-perf-monitoring`, and statistics for processed/generated SCoPs and generated loop classes.

## Control Flow

`generateCode()` first checks that `IslAstInfo` and `Scop` share the same ISL context. This protects against stale analysis objects that may refer to a different SCoP. It then exits if the AST root is null.

Before modifying IR, it collects SCoP statistics. It simplifies the region, creates a `PollyIRBuilder` with `ScopAnnotator`, inserts a conditional SCoP execution structure with `executeScopConditionally()`, removes lifetime markers, and creates an `IslNodeBuilder`.

New arrays are allocated before alias scopes are built because annotation needs known base pointers. Optional performance monitoring inserts region start/end probes.

The runtime condition is built in stages. Invariant loads are preloaded first. If preloading fails, the previously inserted branch condition is forced false, the optimized path blocks are marked unreachable, and dominator information is repaired. If preloading succeeds, parameters and runtime checks are generated, the branch condition is replaced with the runtime check, fallback loops are marked with vectorization-disabled metadata, and `IslNodeBuilder` lowers the ISL AST into LLVM IR.

Finally, the generated main function and any parallel subfunctions are optionally verified, and the function receives the `"polly-optimized"` attribute so later cleanup passes can run.

## Dependencies

This file depends on `CodeGen/IRBuilder.h`, `IslAst.h`, `IslNodeBuilder.h`, `PerfMonitor.h`, `Utils.h`, `DependenceInfo.h`, `ScopInfo.h`, and `ScopHelper.h`.

LLVM dependencies include `LoopInfo`, `RegionInfo`, `DominatorTree`, `Function`, verifier APIs, loop metadata utilities, and basic block manipulation through codegen utilities.

It also depends on ISL AST node/expression handles passed through `IslAstInfo`.

## Integration Points

`CodeGeneration.cpp` sits between analysis/scheduling and low-level IR emission. It consumes `ScopInfo` output and `IslAstInfo` output, then coordinates `IslNodeBuilder`, `BlockGenerator`, `RegionGenerator`, `IslExprBuilder`, and `ScopAnnotator`.

The generated runtime check uses the run condition produced by `IslAst.cpp`, plus parameters and invariant-load values produced by `IslNodeBuilder`.

The function attribute `"polly-optimized"` is an integration signal for downstream cleanup. The loop metadata adjustment on fallback loops integrates with LLVM's loop vectorizer to avoid vectorizing the original fallback version.

`RegionInfo`, `DominatorTree`, `LoopInfo`, and `ScalarEvolution` must remain sufficiently consistent for later passes; this file initiates or delegates the repairs.

## Risks

The stale-analysis guard is important. Removing or weakening the ISL context check can make codegen use an AST or dependences for a different SCoP, leading to miscompilation.

The order of branch insertion, parameter generation, invariant load preloading, and runtime check creation is deliberate. Generating parameters too early can introduce scalar dependences into the original SCoP path.

Failure fallback must leave valid IR and valid dominance. The preloading-failure path mutates the branch, creates unreachable blocks, and adjusts dominators; incomplete updates can create verifier failures.

Lifetime marker removal is conservative. It avoids known stack coloring issues but can reduce lifetime information. Reintroducing lifetime handling would need path-consistency tests.

The file assumes non-top-level simple regions after `simplifyRegion()`. Changes to region simplification or SCoP boundaries can break assertions or region info repairs.

## Test and Build Signals

This file is part of `ISL_CODEGEN_FILES` and compiled into the `Polly` target by `polly/lib/CMakeLists.txt`.

Useful test signals include Polly ISL codegen tests that check runtime check insertion, fallback behavior, invariant-load preloading failure, lifetime marker handling, performance monitoring, vectorizer-disable metadata on fallback loops, and verification with `-polly-codegen-verify`.

Failure signatures include invalid LLVM IR after codegen, stale AST debug messages, missing `"polly-optimized"` attributes, incorrect branch runtime checks, or region/dominator verifier failures.
