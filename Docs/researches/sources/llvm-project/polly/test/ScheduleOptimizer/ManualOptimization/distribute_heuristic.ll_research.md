# Research: sources/llvm-project/polly/test/ScheduleOptimizer/ManualOptimization/distribute_heuristic.ll

## Purpose
This ScheduleOptimizer regression checks pragma-driven/manual optimization behavior for `distribute_heuristic`. It verifies that Polly applies, refuses, or ignores manual unroll/distribution metadata as described by the expected schedule or warning.
Source comments expose the intended high-level case: `ON-NEXT: schedule: "[n] -> [{ Stmt_body[i0] -> [(i0)] }]"` `ON-NEXT: schedule: "[n] -> [{ Stmt_body_b[i0] -> [(i0)] }]"` `OFF-LABEL: Printing analysis 'Polly - Optimize schedule of SCoP' for region: 'for => return' in function 'f...`.

## Important APIs/Data Structures
- Entry function(s): `define void @func(i32 %n, ptr noalias nonnull %A, ptr noalias nonnull %B) {`
- Principal IR values include `%A`, `%B`, `%n`.
- The test carries 2 metadata/debug node(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for`, `inc`, `exit`, `return`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl>`.
- Notable Polly options: `-polly-pragma-based-opts=0`, `-polly-pragma-based-opts=1`, `-polly-print-opt-isl`, `-polly-reschedule=0`.
- Loop/debug metadata is semantically relevant for diagnostics or pragma/manual optimization tests.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 2 command(s).
- `RUN: opt %loadNPMPolly -polly-reschedule=0 -polly-pragma-based-opts=1 '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s --match-full-lines --check-prefix=ON`
- `RUN: opt %loadNPMPolly -polly-reschedule=0 -polly-pragma-based-opts=0 '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s --match-full-lines --check-prefix=OFF`
- `FileCheck` signal count: 2 relevant directive(s); representative expectations: `ON: Printing analysis 'Polly - Optimize schedule of SCoP' for region: 'for => return' in function 'func':` / `ON: Calculated schedule:`.
