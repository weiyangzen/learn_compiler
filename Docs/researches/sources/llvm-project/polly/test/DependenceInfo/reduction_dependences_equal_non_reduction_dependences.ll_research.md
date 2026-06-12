# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_dependences_equal_non_reduction_dependences.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `This loopnest contains a reduction which imposes the same dependences as the` `accesses to the array A. We need to ensure we keep the dependences of A.` `   void AandSum(int *restrict sum, int *restrict A) {` `     for (int i = 0; i < 1024; i++) {`.

## Important APIs/Data Structures
- Functions under test: `@AandSum` with return `void` and parameters `ptr noalias %sum, ptr noalias %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%sum`, `%A`, `%arrayidx`, `%arrayidx1`, `%arrayidx2`, `%arrayidx5`, `%arrayidx8`.
- Operation mix extracted from the file: 4 loads, 3 stores, 1 phi nodes, 5 GEPs, 10 arithmetic ops, 4 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      RAW dependences:`; `CHECK-NEXT:     { Stmt_for_body[i0] -> Stmt_for_body[1 + i0] : 0 <= i0 <= 1022 }`; `CHECK-NEXT: WAR dependences:`; `CHECK-NEXT: WAW dependences:`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-stmt-granularity=bb '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %A, i32 %i.0` ; `%tmp = load i32, ptr %arrayidx, align 4` ; `%arrayidx1 = getelementptr inbounds i32, ptr %A, i32 %sub` ; `%tmp1 = load i32, ptr %arrayidx1, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
