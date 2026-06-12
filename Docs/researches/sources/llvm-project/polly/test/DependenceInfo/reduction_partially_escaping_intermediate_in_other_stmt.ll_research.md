# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_partially_escaping_intermediate_in_other_stmt.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `void f(int N, int * restrict sums, int * restrict escape) {` `  for (int i = 0; i < 1024; i++) {` `    for (int j = 0; j < 1024; j++) {` `      sums[i] += 5;`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `i32 %N, ptr noalias %sums, ptr noalias %escape`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%sums`, `%escape`, `%arrayidx`, `%arrayidx6`, `%arrayidx9`.
- Operation mix extracted from the file: 2 loads, 2 stores, 2 phi nodes, 3 GEPs, 7 arithmetic ops, 10 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Reduction dependences:`; `CHECK-NEXT:     [N] -> { Stmt_for_body3[i0, i1] -> Stmt_for_body3[i0, 1 + i1] : 0 <= i0 <= 1023 and i1 >= 0 and 1024 - N + i0 <= i1 <= 1022 }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `if.then`, `if.end`, `for.inc`, `for.end`, `for.inc10`, `for.end12`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end12`; conditional branch to `%for.body3` or `%for.end`; conditional branch to `%if.then` or `%if.end`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -aa-pipeline=basic-aa -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %sums, i32 %i.0` ; `%tmp = load i32, ptr %arrayidx, align 4` ; `store i32 %add, ptr %arrayidx, align 4` ; `%arrayidx6 = getelementptr inbounds i32, ptr %sums, i32 %i.0`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
