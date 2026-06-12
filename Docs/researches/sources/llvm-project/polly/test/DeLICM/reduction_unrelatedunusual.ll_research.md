# Research: sources/llvm-project/polly/test/DeLICM/reduction_unrelatedunusual.ll

## Purpose
This LLVM IR lit test exercises Polly DeLICM on scalar-to-memory mapping and validates whether the pass may safely rewrite or must reject the candidate.
It is a reduction-oriented DeLICM case that tries to map a loop-carried scalar recurrence onto an array element when lifetimes allow it.
Source comments capture the scenario: `Map %add and %phi to A[j].` `The non-analyzable store to C[0] is unrelated and can be ignored.` `   void func(double *A) {` `     for (int j = 0; j < 2; j += 1) { /* outer */`.

## Important APIs/Data Structures
- Functions under test: `@func` with return `void` and parameters `ptr noalias nonnull %A, ptr noalias nonnull %C`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%C`, `%A_idx`.
- Operation mix extracted from the file: 4 stores, 10 phi nodes, 1 GEPs, 6 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      After accesses {`; `CHECK-NEXT:     Stmt_outer_for`; `CHECK-NEXT:             MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`; `CHECK-NEXT:                 { Stmt_outer_for[i0] -> MemRef_phi__phi[] };`.

## Control Flow
- Basic-block order/significant labels: `entry`, `outer.for`, `outer.inc`, `outer.exit`, `return`.
- Conditional control-flow sites include conditional branch to `%reduction.for` or `%outer.exit`; conditional branch to `%body` or `%reduction.exit`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-stmt-granularity=bb -polly-delicm-partial-writes=true '-passes=polly-custom<delicm>' -polly-print-delicm -disable-output < %s | FileCheck -match-full-lines %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-polly-delicm-partial-writes=true`, `-passes=polly-custom<delicm>'`, `-polly-print-delicm`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with the `polly-custom<...;delicm>` or DeLICM pass pipeline and the `-polly-print-delicm` diagnostic stream.
- The memory-access mapping feeds Polly code generation only if DeLICM proves the scalar lifetime and occupied-memory constraints are legal.
- Representative memory-related IR lines: `store double 21.0, ptr %C` ; `store double 41.0, ptr %C` ; `%A_idx = getelementptr inbounds double, ptr %A, i32 %j` ; `store double %phi, ptr %A_idx`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 37 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
