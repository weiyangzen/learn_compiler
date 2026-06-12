# Research: sources/llvm-project/polly/test/IstAstInfo/reduction_different_reduction_clauses.ll

## Purpose
This IstAstInfo regression verifies alias-aware runtime condition generation for `reduction_different_reduction_clauses`. It checks how Polly's AST printer combines SCoP domain guards with memory-disjointness predicates under selected alias-analysis pipelines.
Source comments expose the intended high-level case: `void f(int N, int *restrict sum1, int *restrict sum2, int *restrict prod,` `int *restrict and, int *restrict or ) {` `for (int i = 0; i < N; i++) {`.

## Important APIs/Data Structures
- Entry function(s): `define void @f(i32 %N, ptr noalias %sum1, ptr noalias %sum2, ptr noalias %prod, ptr noalias %and, ptr noalias %or) {`
- Principal IR values include `%N`, `%and`, `%or`, `%prod`, `%sum1`, `%sum2`.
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
- Notable Polly options: `-polly-ast-detect-parallel`, `-polly-print-ast`.
- Alias-analysis configuration is part of the checked behavior: `basic-aa`.
- The module includes target datalayout/triple information so ScalarEvolution and pointer arithmetic match the intended platform model.

## Integration Points
- Integrates with Polly AST generation and IstAstInfo printing; regressions usually surface as changed guard syntax, pragma placement, or statement/access names.

## Risks
- Main risk is under-constraining runtime alias checks and optimizing overlapping memory ranges, or over-constraining them and falling back to original code unnecessarily.

## Test/Build Signals
- `RUN:` coverage: 1 command(s).
- `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<ast>' -polly-print-ast -polly-ast-detect-parallel -disable-output < %s | FileCheck %s`
- `FileCheck` signal count: 4 relevant directive(s); representative expectations: `CHECK: #pragma simd reduction (+ : MemRef_sum{{[1,2]}}, MemRef_sum{{[1,2]}}) reduction (* : MemRef_prod) reduction (|...` / `CHECK: #pragma known-parallel reduction (+ : MemRef_sum{{[1,2]}}, MemRef_sum{{[1,2]}}) reduction (* : MemRef_prod) re...` / `CHECK: for (int c0 = 0; c0 < N; c0 += 1)` / `CHECK: Stmt_for_body(c0);`.
