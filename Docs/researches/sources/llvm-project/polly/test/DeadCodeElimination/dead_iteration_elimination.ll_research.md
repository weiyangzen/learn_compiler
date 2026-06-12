# Research: sources/llvm-project/polly/test/DeadCodeElimination/dead_iteration_elimination.ll

## Purpose
This LLVM IR lit test exercises Polly dead-code and dead-iteration elimination on scheduled SCoP statements and verifies which statements remain observable.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `for(i = 0; i < 200; i++ )` `  A[i] = 2;` `for (i = 0; i < 50; i++ )` `  A[i]  = 5;`.

## Important APIs/Data Structures
- Functions under test: `@main` with return `void` and parameters `none`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%arrayidx.1`, `%arrayidx.2`, `%arrayidx.3`, `%arrayidx.4`.
- Operation mix extracted from the file: 1 loads, 4 stores, 4 phi nodes, 4 GEPs, 8 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: for (int c0 = 50; c0 <= 99; c0 += 1)`; `CHECK:   Stmt_for_body_1(c0);`; `CHECK: for (int c0 = 110; c0 <= 199; c0 += 1)`; `CHECK: for (int c0 = 0; c0 <= 49; c0 += 1)`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.body.1`, `exit.1`, `for.body.2`, `exit.2`, `for.body.3`, `exit.3`, `for.body.4`, `exit.4`.
- Conditional control-flow sites include conditional branch to `%for.body.1` or `%exit.1`; conditional branch to `%for.body.2` or `%exit.2`; conditional branch to `%for.body.4` or `%exit.4`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt -S %loadNPMPolly '-passes=polly-custom<dce;ast>' -polly-print-ast -polly-dependences-analysis-type=value-based -polly-dce-precise-steps=2 < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<dce;ast>'`, `-polly-print-ast`, `-polly-dependences-analysis-type=value-based`, `-polly-dce-precise-steps=2`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dead-code elimination after SCoP construction and scheduling, using FileCheck to verify removed or retained statements.
- Observable stores, compute-out values, non-affine blocks, and schedule validity are the main integration boundaries.
- Representative memory-related IR lines: `%arrayidx.1 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.1` ; `store i32 2, ptr %arrayidx.1, align 4` ; `%arrayidx.2 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.2` ; `store i32 5, ptr %arrayidx.2, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 9 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
