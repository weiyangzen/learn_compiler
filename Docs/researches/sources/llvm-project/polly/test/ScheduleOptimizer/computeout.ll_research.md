# Research: sources/llvm-project/polly/test/ScheduleOptimizer/computeout.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `computeout`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.
Source comments expose the intended high-level case: `for (i = 0; i < 10; i++ )` `for (i = 0; i < 200; i++ )`.

## Important APIs/Data Structures
- Entry function(s): `define void @sequential_writes() {`
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `S1`, `exit.1`, `S2`, `exit.2`, `S3`, `exit.3`.
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 6 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 3 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-dependences-computeout=1`, `-polly-isl-arg=--no-schedule-serialize-sccs`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 2 command(s).
- `RUN: opt -S %loadNPMPolly '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -polly-isl-arg=--no-schedule-serialize-sccs -disable-output < %s | FileCheck %s`
- `RUN: opt -S %loadNPMPolly '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -polly-isl-arg=--no-schedule-serialize-sccs -polly-dependences-computeout=1 -disable-output < %s | FileCheck %s -check-prefix=TIMEOUT`
- `FileCheck` signal count: 14 relevant directive(s); representative expectations: `CHECK: for (int c0 = 0; c0 <= 199; c0 += 1) {` / `CHECK: if (c0 <= 99) {` / `CHECK: Stmt_S1(c0);` / `CHECK: if (c0 <= 9)`.
