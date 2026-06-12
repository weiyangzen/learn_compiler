# Research: sources/llvm-project/polly/test/IstAstInfo/reduction_clauses_multidimensional_access.ll

## Purpose
This IstAstInfo regression verifies reduction recognition and parallel/SIMD annotation for `reduction_clauses_multidimensional_access`. It checks whether Polly emits reduction clauses at the correct loop levels after the original or imported schedule.
Source comments expose the intended high-level case: `void f(int N, int M, int P, int sum[P][M]) {` `for (int i = 0; i < N; i++)` `for (int j = 0; j < P; j++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(i32 %N, i32 %M, i32 %P, ptr %sum) {`
- Principal IR values include `%M`, `%N`, `%P`, `%sum`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.cond4`, `for.body6`, `for.inc`....
- Loop structure is represented by 3 `phi` node(s), typically induction variables or carried scalar values.
- There are 12 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
- Memory traffic is small and intentional: 1 load(s) and 1 store(s) form the dependence/access pattern under test.
- The function exits through 1 `ret` instruction(s), with no runtime harness in the file itself.

## Dependencies
- The test depends on LLVM `opt`, `%loadNPMPolly`, and `FileCheck` through its `RUN:` line(s).
- Polly pass pipeline(s): `polly-custom<ast>`.
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is marking a non-reduction dependence as parallel/reduction-safe, or losing a valid reduction clause after schedule transformations.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 2 relevant directive(s); representative expectations: `CHECK: #pragma known-parallel reduction (^ : MemRef_sum)` / `CHECK: #pragma simd`.
