# Research: sources/llvm-project/polly/test/ScheduleOptimizer/GreedyFuse/nofuse-simple.ll

## Purpose
This ScheduleOptimizer regression checks greedy fusion on the loop nest in `nofuse-simple`. It compares the printed optimized isl schedule against the expected fused, sequenced, or unavailable schedule tree.
Source comments expose the intended high-level case: `This could theoretically be fused by adjusting the offset of the second loop by %k (instead of relying on s...`.

## Important APIs/Data Structures
- Entry function(s): `define void @func(i32 %n, ptr noalias nonnull %A, i32 %k) {`
- Principal IR values include `%A`, `%k`, `%n`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for1`, `inc1`, `exit1`, `for2`, `inc2`, `exit2`, `return`.
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 9 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl>`.
- Notable Polly options: `-polly-loopfusion-greedy=1`, `-polly-postopts=0`, `-polly-print-opt-isl`, `-polly-reschedule=0`, `-polly-reschedule=1`.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 2 command(s).
- `RUN: opt %loadNPMPolly -polly-reschedule=0 -polly-loopfusion-greedy=1 -polly-postopts=0 '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s`
- `RUN: opt %loadNPMPolly -polly-reschedule=1 -polly-loopfusion-greedy=1 -polly-postopts=0 '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 2 relevant directive(s); representative expectations: `CHECK: Calculated schedule:` / `CHECK-NEXT: n/a`.
