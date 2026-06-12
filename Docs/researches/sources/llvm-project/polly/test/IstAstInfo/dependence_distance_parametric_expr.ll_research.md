# Research: sources/llvm-project/polly/test/IstAstInfo/dependence_distance_parametric_expr.ll

## Purpose
This IstAstInfo regression verifies printed minimal dependence-distance pragmas for `dependence_distance_parametric_expr`. The IR encodes loop-carried accesses whose distance is constant, parametric, or piecewise, and FileCheck locks the reported expression.
Source comments expose the intended high-level case: `void f(int *A, int N, int c, int v) {` `for (int j = 0; j < N; j++)` `for (int i = 0; i < N; i++)`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(ptr %A, i32 %N, i32 %c, i32 %v) {`
- Principal IR values include `%A`, `%N`, `%c`, `%v`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc7`....
- Loop structure is represented by 2 `phi` node(s), typically induction variables or carried scalar values.
- There are 8 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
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
- Main risk is printing an unsound dependence-distance expression, which can mislead downstream parallelism/vectorization decisions.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 2 relevant directive(s); representative expectations: `CHECK: #pragma minimal dependence distance: 1` / `CHECK: #pragma minimal dependence distance: max(-c - v, c + v)`.
