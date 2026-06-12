# Research: sources/llvm-project/polly/test/DeLICM/reject_storeinsubregion.ll

## Purpose
This LLVM IR lit test exercises Polly DeLICM on scalar-to-memory mapping and validates whether the pass may safely rewrite or must reject the candidate.
It is a negative DeLICM case for the `storeinsubregion` hazard, expecting the transformation to be rejected or reported as missed.
Source comments capture the scenario: `   void func(double *A) {` `     for (int j = 0; j < 2; j += 1) { /* outer */` `       double phi = 0.0;` `       for (int i = 0; i < 4; i += 1) /* reduction */`.

## Important APIs/Data Structures
- Functions under test: `@func` with return `void` and parameters `ptr noalias nonnull %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%A_idxp`, `%A_idx`.
- Operation mix extracted from the file: 1 loads, 3 stores, 10 phi nodes, 2 GEPs, 8 arithmetic ops, 12 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: store is in a non-affine subregion`.

## Control Flow
- Basic-block order/significant labels: `entry`, `outer.preheader`, `outer.for`, `outer.inc`, `outer.exit`, `return`.
- Conditional control-flow sites include conditional branch to `%reduction.preheader` or `%outer.exit`; conditional branch to `%body` or `%reduction.exit`; conditional branch to `%body_true` or `%body_false`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<delicm>' -polly-print-delicm -pass-remarks-missed=polly-delicm -disable-output < %s 2>&1 | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<delicm>'`, `-polly-print-delicm`, `-pass-remarks-missed=polly-delicm`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with the `polly-custom<...;delicm>` or DeLICM pass pipeline and the `-polly-print-delicm` diagnostic stream.
- The memory-access mapping feeds Polly code generation only if DeLICM proves the scalar lifetime and occupied-memory constraints are legal.
- Representative memory-related IR lines: `%A_idxp = getelementptr inbounds double, ptr %A, i32 %j` ; `%dummy = load double, ptr %A_idxp` ; `store double 0.0, ptr %A_idxp` ; `%A_idx = getelementptr inbounds double, ptr %A, i32 %j`.

## Risks
- The regression can fail by becoming too permissive and transforming a case that the test expects to reject or skip.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 1 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
