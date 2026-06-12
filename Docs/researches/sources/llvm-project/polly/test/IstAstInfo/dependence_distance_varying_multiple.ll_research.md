# Research: sources/llvm-project/polly/test/IstAstInfo/dependence_distance_varying_multiple.ll

## Purpose
This IstAstInfo regression verifies alias-aware runtime condition generation for `dependence_distance_varying_multiple`. It checks how Polly's AST printer combines SCoP domain guards with memory-disjointness predicates under selected alias-analysis pipelines.
Source comments expose the intended high-level case: `void f(int *restrict A, int *restrict B, int *restrict C, int *restrict D,` `int *restrict E, int N) {` `for (int i = 0; i < N; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(ptr noalias %A, ptr noalias %B, ptr noalias %C, ptr noalias %D, ptr noalias %E, i32 %N) {`
- Principal IR values include `%A`, `%B`, `%C`, `%D`, `%E`, `%N`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 4 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 5 load(s) and 5 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`, `-polly-stmt-granularity=bb`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is under-constraining runtime alias checks and optimizing overlapping memory ranges, or over-constraining them and falling back to original code unnecessarily.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: #pragma minimal dependence distance: N >= 35 ? 1 : N >= 17 && N <= 34 ? 2 : 5`.
