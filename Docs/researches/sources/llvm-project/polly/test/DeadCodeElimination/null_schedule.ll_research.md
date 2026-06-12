# Research: sources/llvm-project/polly/test/DeadCodeElimination/null_schedule.ll

## Purpose
This LLVM IR lit test exercises Polly dead-code and dead-iteration elimination on scheduled SCoP statements and verifies which statements remain observable.
It checks DCE behavior when a statement has a null or degenerate schedule representation.
Source comments capture the scenario: `A[0] = 1;` `for(i = 0; i < 100; i++ )` `  A[i+1] = A[i] * 2;` `for (i = 0; i < 200; i++ )`.

## Important APIs/Data Structures
- Functions under test: `@main` with return `void` and parameters `none`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%A.current.1`, `%A.next.1`, `%B`, `%B.current.2`, `%A.current.2`.
- Operation mix extracted from the file: 2 loads, 3 stores, 2 phi nodes, 4 GEPs, 4 arithmetic ops, 4 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK-DCE: for (int c0 = 0; c0 <= 199; c0 += 1)`; `CHECK-DCE:   Stmt_for_body_2(c0);`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.body.1`, `exit.1`, `for.body.2`, `exit.3`.
- Conditional control-flow sites include conditional branch to `%for.body.1` or `%exit.1`; conditional branch to `%for.body.2` or `%exit.3`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt -S %loadNPMPolly -aa-pipeline=basic-aa -polly-dependences-analysis-type=value-based '-passes=polly-custom<dce;ast>' -polly-print-ast -disable-output < %s | FileCheck %s -check-prefix=CHECK-DCE`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-dependences-analysis-type=value-based`, `-passes=polly-custom<dce;ast>'`, `-polly-print-ast`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dead-code elimination after SCoP construction and scheduling, using FileCheck to verify removed or retained statements.
- Observable stores, compute-out values, non-affine blocks, and schedule validity are the main integration boundaries.
- Representative memory-related IR lines: `store i32 1, ptr %A, align 4` ; `%A.current.1 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.1` ; `%val1.1 = load i32, ptr %A.current.1, align 4` ; `%A.next.1 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.next.1`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
