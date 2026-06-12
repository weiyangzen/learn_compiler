# Research: sources/llvm-project/polly/test/DependenceInfo/nonaffine-condition-buildMemoryAccess.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `REQUIRES: asserts` `The if condition C[i] is a non-affine condition, which make the nested loop boxed. The memory access for A should be a range A[0...699]. The memory access fo...` `int A[1000], B[1000], C[1000];` `void foo(int n, int m, int N) {`.

## Important APIs/Data Structures
- Functions under test: `@foo` with return `void` and parameters `i32 %n, i32 %m, i32 %N`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%arrayidx`, `%arrayidx7`.
- Operation mix extracted from the file: 1 loads, 3 stores, 2 phi nodes, 3 GEPs, 6 arithmetic ops, 7 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:        MayWriteAccess :=   [Reduction Type: NONE] [Scalar: 0]`; `CHECK-NEXT:       { Stmt_for_body__TO__for_inc11[i0] -> MemRef_A[o0] : 0 <= o0 <= 699 };`; `CHECK-NEXT:   MayWriteAccess :=   [Reduction Type: NONE] [Scalar: 0]`; `CHECK-NEXT:       { Stmt_for_body__TO__for_inc11[i0] -> MemRef_B[700] };`.

## Control Flow
- Basic-block order/significant labels: `entry`, `entry.split`, `for.cond.cleanup`, `for.body`, `for.body5.preheader`, `for.body5`, `for.end`, `for.inc11`.
- Conditional control-flow sites include conditional branch to `%for.inc11` or `%for.body5.preheader`; conditional branch to `%for.end` or `%for.body5`; conditional branch to `%for.cond.cleanup` or `%for.body`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly<no-default-opts>' -polly-allow-nonaffine-loops -polly-allow-nonaffine -debug-only=polly-dependence < %s 2>&1 | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly<no-default-opts>'`, `-polly-allow-nonaffine-loops`, `-polly-allow-nonaffine`, `-debug-only=polly-dependence`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds [1000 x i32], ptr @C, i64 0, i64 %indvars.iv25` ; `%0 = load i32, ptr %arrayidx, align 4` ; `store i32 %add, ptr %arrayidx, align 4` ; `%arrayidx7 = getelementptr inbounds [1000 x i32], ptr @A, i64 0, i64 %indvars.iv`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Non-affine regions can hide memory effects or change statement granularity, so checks must distinguish conservative modeling from missed optimization.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 4 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
