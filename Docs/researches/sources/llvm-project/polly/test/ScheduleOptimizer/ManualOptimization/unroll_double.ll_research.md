# Research: sources/llvm-project/polly/test/ScheduleOptimizer/ManualOptimization/unroll_double.ll

## Purpose
This ScheduleOptimizer regression checks pragma-driven/manual optimization behavior for `unroll_double`. It verifies that Polly applies, refuses, or ignores manual unroll/distribution metadata as described by the expected schedule or warning.
Source comments expose the intended high-level case: `Apply two loop transformations. First partial, then full unrolling.`.

## Important APIs/Data Structures
- Entry function(s): `define void @func(ptr noalias nonnull %A) {`
- Principal IR values include `%A`.
- The test carries 7 metadata/debug node(s), which can affect Polly legality, debug diagnostics, or pass matching.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for`, `inc`, `exit`, `return`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl>`.
- Notable Polly options: `-polly-print-opt-isl`.
- Loop/debug metadata is semantically relevant for diagnostics or pragma/manual optimization tests.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<opt-isl>' -polly-print-opt-isl -disable-output < %s | FileCheck %s --match-full-lines`
- `FileCheck` signal count: 23 relevant directive(s); representative expectations: `CHECK-LABEL: Printing analysis 'Polly - Optimize schedule of SCoP' for region: 'for => return' in function 'func':` / `CHECK: domain: "{ Stmt_body[i0] : 0 <= i0 <= 11 }"` / `CHECK sequence:` / `CHECK: - filter: "{ Stmt_body[i0] : 0 <= i0 <= 3 }"`.
