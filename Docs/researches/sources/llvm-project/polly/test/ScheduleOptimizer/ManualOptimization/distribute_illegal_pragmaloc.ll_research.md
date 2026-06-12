# Research: sources/llvm-project/polly/test/ScheduleOptimizer/ManualOptimization/distribute_illegal_pragmaloc.ll

## Purpose
This ScheduleOptimizer regression checks pragma-driven/manual optimization behavior for `distribute_illegal_pragmaloc`. It verifies that Polly applies, refuses, or ignores manual unroll/distribution metadata as described by the expected schedule or warning.
Source comments expose the intended high-level case: `void foo(double *A,double *B) {` `for (int i = 1; i < 128; ++i) {` `A[i] = i;`.

## Important APIs/Data Structures
- Entry function(s): `define dso_local void @foo(ptr %A, ptr %B) #0 !dbg !7 {`
- Principal IR values include `%A`, `%B`.
- Calls observed: `call void @llvm.dbg.value(metadata ptr %A, metadata !13, metadata !DIExpression()), !dbg !18`, `call void @llvm.dbg.value(metadata ptr %B, metadata !14, metadata !DIExpression()), !dbg !18`, `call void @llvm.dbg.value(metadata i32 1, metadata !15, metadata !DIExpression()), !dbg !19`, plus 2 more.
- The test carries 3 attribute group(s) and 48 metadata/debug node(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.end`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 3 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl>`.
- Notable Polly options: `-polly-pragma-based-opts=1`, `-polly-reschedule=0`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.
- Loop/debug metadata is semantically relevant for diagnostics or pragma/manual optimization tests.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.
- The test validates stderr diagnostics, so wording and debug-location stability matter.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -polly-reschedule=0 -polly-pragma-based-opts=1 -disable-output < %s 2>&1 | FileCheck %s --match-full-lines`
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: warning: distribute_illegal.c:1:42: not applying loop fission/distribution: cannot ensure semantic equivalence...`.
