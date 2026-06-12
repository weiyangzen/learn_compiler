# Research: sources/llvm-project/polly/test/ScheduleOptimizer/ManualOptimization/unroll_partial_followup.ll

## Purpose
This ScheduleOptimizer regression checks pragma-driven/manual optimization behavior for `unroll_partial_followup`. It verifies that Polly applies, refuses, or ignores manual unroll/distribution metadata as described by the expected schedule or warning.
Source comments expose the intended high-level case: `OPT-LABEL: Printing analysis 'Polly - Optimize schedule of SCoP' for region: 'for => return' in function 'f...` `CODEGEN: br i1 %polly.loop_cond, label %polly.loop_header, label %polly.loop_exit, !llvm.loop ![[LOOPID:[0-...` `CODEGEN: ![[LOOPNAME]] = !{!"llvm.loop.id", !"This-is-the-unrolled-loop"}`.

## Important APIs/Data Structures
- Entry function(s): `define void @func(i32 %n, ptr noalias nonnull %A) {`
- Principal IR values include `%A`, `%n`.
- The test carries 6 metadata/debug node(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for`, `inc`, `exit`, `return`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`, `polly-custom<opt-isl>`, `polly<no-default-opts;opt-isl>`.
- Notable Polly options: `-polly-print-ast`, `-polly-print-opt-isl`.
- Loop/debug metadata is semantically relevant for diagnostics or pragma/manual optimization tests.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 3 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s --check-prefix=OPT --match-full-lines`
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s --check-prefix=AST --match-full-lines`
- `RUN: opt %loadNPMPolly '-passes=polly<no-default-opts;opt-isl>' -S < %s | FileCheck %s --check-prefix=CODEGEN`
- `FileCheck` signal count: 5 relevant directive(s); representative expectations: `OPT: domain: "[n] -> { Stmt_body[i0] : 0 <= i0 < n }"` / `OPT: mark: "Loop with Metadata"` / `OPT: schedule: "[n] -> [{ Stmt_body[i0] -> [(i0 - (i0) mod 4)] }]"` / `OPT: sequence:`.
