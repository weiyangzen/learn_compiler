# Research: sources/llvm-project/polly/test/MaximalStaticExpansion/working_expansion_multiple_dependences_per_statement.ll

## Purpose
This regression exercises Polly maximal static expansion for `working_expansion_multiple_dependences_per_statement`. It checks whether scalar or memory dependences are expanded, preserved, or rejected according to the access pattern encoded in the IR.
Source comments expose the intended high-level case: `void mse(double A[Ni], double B[Nj], double C[Nj], double D[Nj]) {` `int i,j;` `for (j = 0; j < Ni; j++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @mse(ptr %A, ptr %B, ptr %C, ptr %D) {`
- Principal IR values include `%A`, `%B`, `%C`, `%D`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `entry.split`, `for.body`, `for.body4`, `for.end`, `for.body9`, `for.end15`, `for.end26`.
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 7 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 2 load(s) and 4 store(s) form the dependence/access pattern under test.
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

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<mse>' -polly-print-mse -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 10 relevant directive(s); representative expectations: `CHECK: double MemRef_B_Stmt_for_body4_expanded[10000][10000]; // Element size 8` / `CHECK: double MemRef_D_Stmt_for_body9_expanded[10000][10000]; // Element size 8` / `CHECK: i64 MemRef_A_Stmt_for_end15_expanded[10000]; // Element size 8` / `CHECK: i64 MemRef_C_Stmt_for_end15_expanded[10000]; // Element size 8`.
