# Research: sources/llvm-project/polly/test/ScheduleOptimizer/line-tiling-2.ll

## Purpose
This ScheduleOptimizer regression checks Polly's optimized schedule/AST output for `line-tiling-2`. It focuses on tiling, strip-mining, parallel annotation, compute-out behavior, or GEMM pattern scheduling depending on the encoded loop nest.

## Important APIs/Data Structures
- Entry function(s): `define void @line(ptr %A) {`
- Principal IR values include `%A`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `entry.split`, `for.body3.lr.ph`, `for.body3`, `for.inc5`, `for.end7`.
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 0 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<opt-isl;ast>`.
- Notable Polly options: `-polly-print-ast`, `-polly-tile-sizes=1,64`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly schedule optimization, isl schedule-tree construction, and AST printing/codegen verification where requested.

## Risks
- Main risk is a schedule-tree change that looks cosmetic but alters fusion, tiling, vectorization, or legality assumptions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-tile-sizes=1,64 '-passes=polly-custom<opt-isl;ast>' -polly-print-ast -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 4 relevant directive(s); representative expectations: `CHECK: for (int c0 = 0; c0 <= 1023; c0 += 1)` / `CHECK: for (int c1 = 0; c1 <= 7; c1 += 1)` / `CHECK: for (int c3 = 0; c3 <= 63; c3 += 1)` / `CHECK: Stmt_for_body3(c0, 64 * c1 + c3);`.
