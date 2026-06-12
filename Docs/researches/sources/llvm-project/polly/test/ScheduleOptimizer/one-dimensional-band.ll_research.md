# Research: sources/llvm-project/polly/test/ScheduleOptimizer/one-dimensional-band.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `one-dimensional-band`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.
Source comments expose the intended high-level case: `void jacobi1d(long T, long N, float *A, float *B) {` `for (t = 0; t < T; t++) {` `for (i = 1; i < N - 1; i++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @jacobi1d(i64 %T, i64 %N, ptr %A, ptr %B) {`
- Principal IR values include `%A`, `%B`, `%N`, `%T`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.cond11`....
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 12 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 6 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 6 relevant directive(s); representative expectations: `CHECK: for (int c0 = 0; c0 < T; c0 += 1) {` / `CHECK: for (int c1 = 0; c1 < N - 2; c1 += 1)` / `CHECK: Stmt_for_body3(c0, c1);` / `CHECK: Stmt_for_body15(c0, c1);`.
