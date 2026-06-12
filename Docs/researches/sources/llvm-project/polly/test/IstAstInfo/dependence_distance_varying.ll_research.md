# Research: sources/llvm-project/polly/test/IstAstInfo/dependence_distance_varying.ll

## Purpose
This IstAstInfo regression verifies printed minimal dependence-distance pragmas for `dependence_distance_varying`. The IR encodes loop-carried accesses whose distance is constant, parametric, or piecewise, and FileCheck locks the reported expression.
Source comments expose the intended high-level case: `void f(int *A, int N) {` `for (int i = 0; i < N; i++)` `A[i] = A[N - i] + 1;`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(ptr %A, i32 %N) {`
- Principal IR values include `%A`, `%N`.
- Polly-facing data structures are implicit in the printed names: SCoP statements such as `Stmt_*`, memory references such as `MemRef_*`, and isl sets/maps embedded in expected output.

## Control Flow
- Basic blocks include `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Loop structure is represented by 1 `phi` node(s), typically induction variables or carried scalar values.
- There are 4 branch instruction(s) steering preheader, loop body, latch, and exit blocks.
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
- `FileCheck` signal count: 1 relevant directive(s); representative expectations: `CHECK: #pragma minimal dependence distance: -(N % 2) + 2`.
