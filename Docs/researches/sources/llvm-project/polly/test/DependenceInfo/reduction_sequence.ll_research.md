# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_sequence.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `   void manyreductions(long *A) {` `     for (long i = 0; i < 1024; i++)` `       for (long j = 0; j < 1024; j++)` `         *A += 42;`.

## Important APIs/Data Structures
- Functions under test: `@manyreductions` with return `void` and parameters `ptr %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`.
- Operation mix extracted from the file: 14 loads, 14 stores, 28 phi nodes, 42 arithmetic ops, 112 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: 	RAW dependences:`; `CHECK-NEXT: 		{ Stmt_bb90[1023, 1023] -> Stmt_bb102[o0, o1] : o0 <= 1023 and o1 >= 0 and -1024o0 < o1 <= 1023; Stmt_bb90[i0, i1] -> Stmt_bb102[0, 0] : i0 >= 0 and 0 <= i1 <= 104...`; `CHECK-NEXT: 	WAR dependences:`; `CHECK-NEXT:     { Stmt_bb90[1023, 1023] -> Stmt_bb102[o0, o1] : o0 <= 1023 and o1 >= 0 and -1024o0 < o1 <= 1023; Stmt_bb90[i0, i1] -> Stmt_bb102[0, 0] : i0 >= 0 and 0 <= i1 <= 1...`.

## Control Flow
- Basic-block order/significant labels: `bb`, `bb28`, `bb29`, `bb30`, `bb31`, `bb33`, `bb35`, `bb36`, `bb38`, `bb39`, `bb40`, `bb41`, `bb42`, `bb45`, `bb47`, `bb48`.
- Conditional control-flow sites include conditional branch to `%bb29` or `%bb38`; conditional branch to `%bb31` or `%bb35`; conditional branch to `%bb40` or `%bb50`; conditional branch to `%bb42` or `%bb47`; conditional branch to `%bb52` or `%bb62`; conditional branch to `%bb54` or `%bb59`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%tmp = load i64, ptr %A, align 8` ; `store i64 %tmp32, ptr %A, align 8` ; `%tmp43 = load i64, ptr %A, align 8` ; `store i64 %tmp44, ptr %A, align 8`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 10 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
