# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_multiple_loops_array_sum_3.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `int f(int * __restrict__ A) {` `  int i, j, sum = 0;` `  for (k = 0; k < 37; k = g(k)) {` `    for (i = 0; i < 100; i++) {`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `i32` and parameters `ptr noalias %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%sum.04.reg2mem`, `%sum.12.reg2mem`, `%arrayidx`.
- Operation mix extracted from the file: 5 loads, 4 stores, 3 phi nodes, 1 GEPs, 6 arithmetic ops, 1 calls, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Reduction dependences:`; `CHECK-NEXT:     { Stmt_for_inc[i0, i1] -> Stmt_for_inc[i0, 1 + i1] : 0 <= i0 <= 99 and 0 <= i1 <= 98 }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `entry.split`, `for.body_outer_split`, `for.body_outer`, `for.body`, `for.inc`, `for.inc5`, `for.bos2`, `for.end7`.
- Conditional control-flow sites include conditional branch to `%for.end7` or `%for.body`; conditional branch to `%for.inc5` or `%for.inc`; conditional branch to `%for.bos2` or `%for.body`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -aa-pipeline=basic-aa -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `store i32 0, ptr %sum.04.reg2mem` ; `%sum.04.reload = load i32, ptr %sum.04.reg2mem` ; `store i32 %mul, ptr %sum.12.reg2mem` ; `%sum.12.reload = load i32, ptr %sum.12.reg2mem`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
