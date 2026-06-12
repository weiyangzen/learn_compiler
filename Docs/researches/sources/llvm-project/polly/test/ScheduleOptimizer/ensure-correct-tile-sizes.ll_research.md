# Research: sources/llvm-project/polly/test/ScheduleOptimizer/ensure-correct-tile-sizes.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `ensure-correct-tile-sizes`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.
Source comments expose the intended high-level case: `incorrect tile size computations.` `The parameters are setup such that Car in `getMacroKernelParams`` `void f(int A[N][N], int B[N][N], int C[N][N]) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(ptr %A, ptr %B, ptr %C) {`
- Principal IR values include `%A`, `%B`, `%C`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.cond6`, `for.body8`, `for.inc`....
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 12 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 3 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-pattern-matching-based-opts=true`, `-polly-print-ast`, `-polly-process-unprofitable`, `-polly-remarks-minimal`, `-polly-target-1st-cache-level-associativity=3`, `-polly-target-latency-vector-fma=1`, `-polly-target-throughput-vector-fma=1`, `-polly-target-vector-register-bitwidth=4096`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-process-unprofitable -polly-remarks-minimal '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -polly-pattern-matching-based-opts=true -polly-target-throughput-vector-fma=1 -polly-target-latency-...`
- `FileCheck` signal count: 146 relevant directive(s); representative expectations: `CHECK: // 1st level tiling - Tiles` / `CHECK-NEXT: for (int c0 = 0; c0 <= 93; c0 += 1)` / `CHECK-NEXT: for (int c1 = 0; c1 <= 93; c1 += 1) {` / `CHECK-NEXT: // 1st level tiling - Points`.
