# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_privatization_deps.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `   void f(int *sum) {` `     for (int i = 0; i < 1024; i++)` `S0:    sum[i] = 0;` `     for (int i = 0; i < 1024; i++)`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr %sum`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%sum`, `%arrayidx`, `%arrayidx8`, `%arrayidx21`, `%arrayidx22`.
- Operation mix extracted from the file: 2 loads, 3 stores, 4 phi nodes, 4 GEPs, 12 arithmetic ops, 19 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      RAW dependences:`; `CHECK-NEXT:     { Stmt_S1[i0, i1] -> Stmt_S2[-1 + i0 + i1] : 0 <= i0 <= 1023 and i1 >= 0 and -i0 < i1 <= 1024 - i0 and i1 <= 1023; Stmt_S0[i0] -> Stmt_S1[o0, i0 - o0] : i0 <= 10...`; `CHECK-NEXT: WAR dependences:`; `CHECK-NEXT:     { Stmt_S1[i0, i1] -> Stmt_S2[i0 + i1] : i0 >= 0 and 0 <= i1 <= 1023 - i0; Stmt_S2[i0] -> Stmt_S2[1 + i0] : 0 <= i0 <= 1022 }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `S0`, `for.inc`, `for.end`, `for.cond2`, `for.body4`, `for.cond5`, `for.body7`, `S1`, `for.inc10`, `for.end12`, `for.inc13`, `for.end15`, `for.cond17`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end`; conditional branch to `%for.body4` or `%for.end15`; conditional branch to `%for.body7` or `%for.end12`; conditional branch to `%for.body19` or `%for.end25`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %sum, i32 %i.0` ; `store i32 0, ptr %arrayidx, align 4` ; `%arrayidx8 = getelementptr inbounds i32, ptr %sum, i32 %add` ; `%tmp = load i32, ptr %arrayidx8, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
