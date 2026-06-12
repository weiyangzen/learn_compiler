# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_multiple_loops_array_sum.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `Verify that only the inner reduction like accesses cause reduction dependences` `void f(int * restrict A, int * restrict sum) {` `  int i, j, k;` `  for (i = 0; i < 100; i++) {`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr noalias %A, ptr noalias %sum`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%sum`, `%arrayidx`.
- Operation mix extracted from the file: 3 loads, 2 stores, 3 phi nodes, 1 GEPs, 10 arithmetic ops, 12 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Reduction dependences:`; `CHECK-NEXT:     { Stmt_for_body3[i0, i1] -> Stmt_for_body3[i0, 1 + i1] : 0 <= i0 <= 99 and 0 <= i1 <= 98 }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.cond5`, `for.body7`, `for.inc`, `for.end`, `for.inc8`, `for.end10`, `for.inc11`, `for.end13`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end13`; conditional branch to `%for.body3` or `%for.end10`; conditional branch to `%for.body7` or `%for.end`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt -aa-pipeline=basic-aa %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s` | `opt -aa-pipeline=basic-aa %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-level=reference-wise -disable-output < %s | FileCheck %s` | `opt -aa-pipeline=basic-aa %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-level=access-wise -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`, `-polly-dependences-analysis-level=reference-wise`, `-polly-dependences-analysis-level=access-wise`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%tmp = load i32, ptr %sum, align 4` ; `store i32 %mul, ptr %sum, align 4` ; `%arrayidx = getelementptr inbounds i32, ptr %A, i32 %add` ; `%tmp3 = load i32, ptr %arrayidx, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
