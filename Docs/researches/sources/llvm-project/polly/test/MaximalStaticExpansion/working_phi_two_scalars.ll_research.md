# Research: sources/llvm-project/polly/test/MaximalStaticExpansion/working_phi_two_scalars.ll

## Purpose
This regression exercises Polly maximal static expansion for `working_phi_two_scalars`. It checks whether scalar or memory dependences are expanded, preserved, or rejected according to the access pattern encoded in the IR.
Source comments expose the intended high-level case: `void mse(double A[Ni], double B[Nj]) {` `int i,j;` `for (i = 0; i < Ni; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @tmp(ptr %A, ptr %B) {`
- Principal IR values include `%A`, `%B`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `entry.split`, `for.body`, `for.inc`, `for.inc4`, `for.end6`.
- Loop structure is represented by 8 `phi` node(s), typically induction variables or carried scalar values.
- There are 5 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<mse>`.
- Notable Polly options: `-polly-print-mse`, `-polly-stmt-granularity=bb`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with the maximal static expansion optimization path and its dependence analysis; expected output distinguishes expanded arrays/scalars from original accesses.

## Risks
- Main risk is expanding values with unresolved dependences or failing to expand legal cases, changing both memory footprint and semantics.
- Negative checks are important here; adding an unexpected pragma, schedule node, or diagnostic would be a regression.
- The test validates stderr diagnostics, so wording and debug-location stability matter.

## Test/Build Signals
- `RUN:` coverage: 2 command(s).
- `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<mse>' -polly-print-mse -disable-output < %s | FileCheck %s`
- `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<mse>' -polly-print-mse -pass-remarks-analysis=polly-mse -disable-output < %s 2>&1 | FileCheck %s --check-prefix=MSE`
- `FileCheck` signal count: 20 relevant directive(s); representative expectations: `CHECK-DAG: double MemRef_add_lcssa__phi_Stmt_for_inc4_expanded[10000]; // Element size 8` / `CHECK-DAG: double MemRef_tmp2_13__phi_Stmt_for_inc_expanded[10000][10000]; // Element size` / `CHECK-DAG: double MemRef_conv_lcssa__phi_Stmt_for_inc4_expanded[10000]; // Element size 8` / `CHECK-DAG: double MemRef_tmp_12__phi_Stmt_for_inc_expanded[10000][10000]; // Element size 8`.
