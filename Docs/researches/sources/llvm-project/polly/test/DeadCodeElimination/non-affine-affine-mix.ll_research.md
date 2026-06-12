# Research: sources/llvm-project/polly/test/DeadCodeElimination/non-affine-affine-mix.ll

## Purpose
This LLVM IR lit test exercises Polly dead-code and dead-iteration elimination on scheduled SCoP statements and verifies which statements remain observable.
It checks DCE behavior when non-affine regions are present in or near otherwise affine control.
Source comments capture the scenario: `   void f(int *A) {` `     for (int i = 0; i < 1024; i++)` `S1:    A[bar(i)] = i;` `     for (int i = 0; i < 1024; i++)`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%arrayidx`, `%arrayidx.2`.
- Operation mix extracted from the file: 2 stores, 2 phi nodes, 2 GEPs, 2 arithmetic ops, 1 calls, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: for (int c0 = 0; c0 <= 1023; c0 += 1)`; `CHECK:   Stmt_S1(c0);`; `CHECK:   Stmt_S2(c0);`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `S1`, `for.inc`, `next`, `for.cond.2`, `S2`, `for.inc.2`, `for.end`.
- Conditional control-flow sites include conditional branch to `%S1` or `%next`; conditional branch to `%S2` or `%for.end`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<dce;ast>' -polly-print-ast -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-allow-nonaffine`, `-passes=polly-custom<dce;ast>'`, `-polly-print-ast`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dead-code elimination after SCoP construction and scheduling, using FileCheck to verify removed or retained statements.
- Observable stores, compute-out values, non-affine blocks, and schedule validity are the main integration boundaries.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %A, i32 %nonaff` ; `store i32 %i.0, ptr %arrayidx, align 4` ; `%arrayidx.2 = getelementptr inbounds i32, ptr %A, i32 %i.2` ; `store i32 %i.2, ptr %arrayidx.2, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Non-affine regions can hide memory effects or change statement granularity, so checks must distinguish conservative modeling from missed optimization.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 4 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
