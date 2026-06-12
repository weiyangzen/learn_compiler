# Research: sources/llvm-project/polly/test/ScheduleOptimizer/focaltech_test_detail_threshold-7bc17e.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `focaltech_test_detail_threshold-7bc17e`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.

## Important APIs/Data Structures
- Entry function(s): `define void @func() {`
- Global objects: `@ft8006m_g_stCfg_Incell_DetailThreshold = external dso_local local_unnamed_addr global %struct.stCfg_Incell_DetailThr...`
- Calls observed: `%call15 = call i32 @ft8006m_atoi() #1`
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `if.end`, `for.cond`, `for.cond21`, `for.body23`, `for.cond28`, `for.body30`, `for.inc39`....
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 7 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 2 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl>`.
- Notable Polly options: `-polly-invariant-load-hoisting`, `-polly-print-opt-isl`, `-polly-vectorizer=stripmine`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -polly-vectorizer=stripmine -polly-invariant-load-hoisting -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 35 relevant directive(s); representative expectations: `CHECK-LABEL: Printing analysis 'Polly - Optimize schedule of SCoP' for region: 'for.cond => cleanup' in function 'func':` / `CHECK: Calculated schedule:` / `CHECK: domain: "[call15] -> { Stmt_for_body30[i0, i1] : 0 <= i0 <= 59 and 0 <= i1 <= 59; Stmt_for_body23[i0, i1] : 0 ...` / `CHECK: child:`.
