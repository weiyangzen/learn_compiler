# Research: sources/llvm-project/polly/test/ScheduleOptimizer/full_partial_tile_separation.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `full_partial_tile_separation`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.

## Important APIs/Data Structures
- Entry function(s): `define void @kernel_gemm(i32 %ni, i32 %nj, i32 %nk, double %alpha, double %beta, ptr %C, ptr %A, ptr %B) #0 {`
- Principal IR values include `%A`, `%B`, `%C`, `%alpha`, `%beta`, `%ni`, `%nj`, `%nk`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond.1.preheader.lr.ph`, `for.cond.1.preheader`, `for.cond.4.preheader.lr.ph`, `for.cond.4.preheader`, `for.body.6.lr.ph`, `for.body.6`, `for.cond.4.for.inc.17_crit_edge`....
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 12 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 3 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-pattern-matching-based-opts=false`, `-polly-print-ast`, `-polly-vectorizer=stripmine`.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt -S %loadNPMPolly -polly-pattern-matching-based-opts=false -polly-vectorizer=stripmine '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 26 relevant directive(s); representative expectations: `CHECK: // 1st level tiling - Tiles` / `CHECK-NEXT: #pragma known-parallel` / `CHECK-NEXT: for (int c0 = 0; c0 <= floord(ni - 1, 32); c0 += 1)` / `CHECK-NEXT: for (int c1 = 0; c1 <= floord(nj - 1, 32); c1 += 1)`.
