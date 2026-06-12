# Research: sources/llvm-project/polly/test/FlattenSchedule/gemm.ll

## Purpose
This LLVM IR lit test exercises Polly schedule flattening for a loop nest and verifies the resulting statement schedules.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `dgemm kernel` `C := alpha*A*B + beta*C` `C[ni][nj]` `A[ni][nk]`.

## Important APIs/Data Structures
- Functions under test: `@gemm` with return `void` and parameters `i32 %ni, i32 %nj, i32 %nk, double %alpha, double %beta, ptr noalias nonnull %C, ptr noalias nonnull %A, ptr noalias nonnull %B`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%C`, `%A`, `%B`, `%c_idx_i`, `%c_idx_ij`, `%a_idx_i`, `%b_idx_k`, `%a_idx_ik`, `%b_idx_kj`.
- Operation mix extracted from the file: 4 loads, 3 stores, 3 phi nodes, 6 GEPs, 10 arithmetic ops, 12 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Schedule before flattening {`; `CHECK-NEXT:     { Stmt_nk_alpha[i0, i1, i2] -> [i0, i1, 1, i2] }`; `CHECK-NEXT:     { Stmt_nj_beta[i0, i1] -> [i0, i1, 0, 0] }`; `CHECK-NEXT: }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `ni.for`, `ni.inc`, `ni.exit`, `return`.
- Conditional control-flow sites include conditional branch to `%nj.for` or `%ni.exit`; conditional branch to `%nj_beta` or `%nj.exit`; conditional branch to `%nk_alpha` or `%nk.exit`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<flatten>' -polly-print-flatten-schedule -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<flatten>'`, `-polly-print-flatten-schedule`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with the schedule-flattening pipeline and schedule-tree diagnostics for a GEMM-like loop nest.
- The flattened schedule must preserve dependence legality while changing statement dimensionality/order.
- Representative memory-related IR lines: `%c_idx_i = getelementptr inbounds double, ptr %C, i32 %c_stride` ; `%c_idx_ij = getelementptr inbounds double, ptr %c_idx_i, i32 %j` ; `%c = load double, ptr %c_idx_ij` ; `store double %c_beta, ptr %c_idx_ij`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
