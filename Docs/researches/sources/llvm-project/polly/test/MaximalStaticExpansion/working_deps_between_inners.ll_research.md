# Research: sources/llvm-project/polly/test/MaximalStaticExpansion/working_deps_between_inners.ll

## Purpose
This regression exercises Polly maximal static expansion for `working_deps_between_inners`. It checks whether scalar or memory dependences are expanded, preserved, or rejected according to the access pattern encoded in the IR.
Source comments expose the intended high-level case: `void tmp3(double A[Ni], double B[Nj]) {` `int i,j;` `for (i = 0; i < Ni; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @mse(ptr %A, ptr %B) {`
- Principal IR values include `%A`, `%B`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `entry.split`, `for.body`, `for.body3`, `for.end`, `for.body7`, `for.body11`, `for.inc22`....
- Loop structure is represented by 4 `phi` node(s), typically induction variables or carried scalar values.
- There are 9 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 2 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<mse>`.
- Notable Polly options: `-polly-print-mse`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with the maximal static expansion optimization path and its dependence analysis; expected output distinguishes expanded arrays/scalars from original accesses.

## Risks
- Main risk is expanding values with unresolved dependences or failing to expand legal cases, changing both memory footprint and semantics.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<mse>' -polly-print-mse -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 5 relevant directive(s); representative expectations: `CHECK: double MemRef_B_Stmt_for_body3_expanded[10000][10000]; // Element size 8` / `CHECK: double MemRef_A_Stmt_for_body11_expanded[10000][10000][10000]; // Element size 8` / `CHECK: new: { Stmt_for_body3[i0, i1] -> MemRef_B_Stmt_for_body3_expanded[i0, i1] };` / `CHECK: new: { Stmt_for_body11[i0, i1, i2] -> MemRef_B_Stmt_for_body3_expanded[i0, i2] };`.
