# Research: sources/llvm-project/polly/test/ScheduleOptimizer/SIMDInParallelFor.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `SIMDInParallelFor`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.
Source comments expose the intended high-level case: `Check that there are no nested #pragma omp parallel for inside a` `#pragma omp parallel for loop.` `This test unfortunately is very dependent on the result of the schedule`.

## Important APIs/Data Structures
- Entry function(s): `define dso_local void @main() local_unnamed_addr {`
- Global objects: `@b = external dso_local unnamed_addr global [1984 x [1984 x double]], align 16`, `@c = external dso_local unnamed_addr global [1984 x [1984 x double]], align 16`
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond51.preheader`, `for.cond56.preheader`, `for.cond66.preheader`, `for.body75`, `for.inc92`, `for.inc95`, `for.inc98`.
- Loop structure is represented by 4 `phi` node(s), typically induction variables or carried scalar values.
- There are 8 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 1 store(s) form the dependence/access pattern under test.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-codegen-verify`, `polly-custom<opt-isl;ast;codegen>`.
- Notable Polly options: `-polly-parallel`, `-polly-print-ast`, `-polly-vectorizer=stripmine`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.
- The pipeline reaches Polly code generation, so both analysis output and generated-code legality are integration points.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.
- Negative checks are important here; adding an unexpected pragma, schedule node, or diagnostic would be a regression.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-parallel -polly-vectorizer=stripmine -passes=polly-codegen-verify '-passes=polly-custom<opt-isl;ast;codegen>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 3 relevant directive(s); representative expectations: `CHECK: #pragma omp parallel for` / `CHECK-NOT: #pragma omp parallel for`.
