# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_two_reductions_different_rloops.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `void f(int *restrict A, int *restrict B, int *restrict Values) {` `  for (int i = 0; i < 1024; i++) {` `    for (int j = 0; j < 1024; j++) {` `      A[i] += Values[i + j - 1];`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr noalias %A, ptr noalias %B, ptr noalias %Values`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`, `%Values`, `%arrayidx`, `%arrayidx4`, `%arrayidx8`, `%arrayidx9`.
- Operation mix extracted from the file: 4 loads, 2 stores, 2 phi nodes, 4 GEPs, 10 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      RAW dependences:`; `CHECK-NEXT:     {  }`; `CHECK-NEXT: WAR dependences:`; `CHECK-NEXT: WAW dependences:`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc11`, `for.end13`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end13`; conditional branch to `%for.body3` or `%for.end`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-stmt-granularity=bb '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %Values, i32 %sub` ; `%tmp = load i32, ptr %arrayidx, align 4` ; `%arrayidx4 = getelementptr inbounds i32, ptr %A, i32 %i.0` ; `%tmp2 = load i32, ptr %arrayidx4, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
