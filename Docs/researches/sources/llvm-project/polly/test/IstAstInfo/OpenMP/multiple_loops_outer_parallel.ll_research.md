# Research: sources/llvm-project/polly/test/IstAstInfo/OpenMP/multiple_loops_outer_parallel.ll

## Purpose
This LLVM IR lit test exercises Polly IslAstInfo, especially AST parallelism and alias metadata decisions emitted from a SCoP.
It checks how IslAstInfo classifies loop dimensions for OpenMP parallel generation.
Source comments capture the scenario: `      void jd(int *A) {` `        for (int i = 0; i < 1024; i++)` `          A[i] = 1;` `        for (int i = 0; i < 1024; i++)`.

## Important APIs/Data Structures
- Functions under test: `@jd` with return `void` and parameters `ptr %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%arrayidx`, `%arrayidx6`, `%arrayidx8`.
- Operation mix extracted from the file: 1 loads, 2 stores, 2 phi nodes, 3 GEPs, 4 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:  #pragma omp parallel for`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`, `for.cond2`, `for.body4`, `for.inc9`, `for.end11`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end`; conditional branch to `%for.body4` or `%for.end11`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-parallel -polly-parallel-force -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<ast>'`, `-polly-print-ast`, `-polly-parallel`, `-polly-parallel-force`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with IslAstInfo and OpenMP/alias-analysis reporting, validating how Polly describes generated AST properties.
- The output is consumed by FileCheck as a stable contract for parallel loop classification or alias-check emission.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %A, i64 %indvars.iv1` ; `store i32 1, ptr %arrayidx, align 4` ; `%arrayidx6 = getelementptr inbounds i32, ptr %A, i64 %indvars.iv` ; `%tmp = load i32, ptr %arrayidx6, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
