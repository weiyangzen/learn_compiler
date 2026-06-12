# Research: sources/llvm-project/polly/lib/Transform/Canonicalization.cpp

## Purpose

`Canonicalization.cpp` builds the preparatory LLVM optimization pipeline Polly can run before analysis. The goal is to put IR into a form that SCoP detection and SCoP construction understand more reliably, primarily for early Polly insertion and debugging.

## Important APIs and Data Structures

- `PollyInliner` controls whether an early inliner pipeline is inserted.
- `buildInlinePasses(OptimizationLevel Level)` creates a `ModuleInlinerWrapperPass` with GlobalsAA and profile-summary requirements plus post-order function attributes.
- `polly::buildCanonicalicationPassesForNPM(ModulePassManager &MPM, OptimizationLevel Level)` returns a `FunctionPassManager` with promotion, CSE, instcombine, CFG simplification, tail-call elimination, reassociation, loop rotation, optional inlining, and induction-variable simplification.

## Control Flow

The function pass manager starts with scalar canonicalization passes, rotates loops through a loop pass adaptor, optionally flushes that manager into the module pass manager before running inlining, then rebuilds a smaller cleanup manager. It finishes with another instcombine and induction-variable simplification pass.

## Dependencies

The file depends on Polly `Canonicalization.h` and options plus LLVM New Pass Manager passes from analysis, IPO, scalar transforms, instcombine, loop transforms, utility transforms, and mem2reg.

## Integration Points

`RegisterPasses.cpp` calls `buildCanonicalicationPassesForNPM` when Polly is inserted early. The resulting function manager is wrapped into module-level execution before the Polly function pass and before optional dump points.

## Risks

Pass ordering affects SCoP detectability. Too little canonicalization leaves hard-to-analyze IR; too much can increase compile time or obscure source structure. The optional inliner changes module/function pass boundaries and requires analysis invalidation so `GlobalsAA` can be rebuilt correctly. The function name contains the existing spelling `Canonicalication`, so external references must match it.

## Test and Build Signals

Build signals include compatibility with LLVM pass constructors and adaptors. Behavioral tests should compare SCoP detection with and without `-polly-run-inliner`, verify early-pipeline insertion, and check that cleanup after Polly still leaves valid IR.
