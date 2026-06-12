# Research: sources/llvm-project/polly/test/IstAstInfo/OpenMP/nested_loop_both_parallel_parametric.ll

## Purpose
This LLVM IR lit test exercises Polly IslAstInfo, especially AST parallelism and alias metadata decisions emitted from a SCoP.
It checks how IslAstInfo classifies loop dimensions for OpenMP parallel generation.
Source comments capture the scenario: `int A[1024][1024];` `void bar(int n) {` `  for (i = 0; i < n; i++)` `    for (j = 0; j < n; j++)`.

## Important APIs/Data Structures
- Functions under test: `@bar` with return `void` and parameters `i64 %n`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%scevgep`.
- Operation mix extracted from the file: 1 stores, 2 phi nodes, 1 GEPs, 2 arithmetic ops, 6 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: if (n <= 1024)`; `CHECK:   #pragma omp parallel for`; `CHECK:   for (int c0 = 0; c0 < n; c0 += 1)`; `CHECK:     #pragma simd`.

## Control Flow
- Basic-block order/significant labels: `start`, `loop.i`, `loop.j`, `loop.body`, `loop.j.backedge`, `loop.i.backedge`, `ret`.
- Conditional control-flow sites include conditional branch to `%loop.j` or `%ret`; conditional branch to `%loop.body` or `%loop.i.backedge`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-parallel -polly-parallel-force -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<ast>'`, `-polly-print-ast`, `-polly-parallel`, `-polly-parallel-force`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with IslAstInfo and OpenMP/alias-analysis reporting, validating how Polly describes generated AST properties.
- The output is consumed by FileCheck as a stable contract for parallel loop classification or alias-check emission.
- Representative memory-related IR lines: `%scevgep = getelementptr [1024 x [1024 x i32] ], ptr @A, i64 0, i64 %j, i64 %i` ; `store i32 1, ptr %scevgep`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 6 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
