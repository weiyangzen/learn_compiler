# Research: sources/llvm-project/polly/test/DependenceInfo/generate_may_write_dependence_info.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on may-write dependence modeling and whether may writes interact correctly with must writes.
Source comments capture the scenario: `                    for (int i = 0; i < N; i++) {` `A.must.write.20:      A[i] = 20;` `compute.i.square:    if (i * i)` `A.may.write.90:         A[i] = 90;`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr %A, ptr %B`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`, `%arrayidx`, `%arrayidx2`, `%arrayidx4`, `%arrayidx6`, `%arrayidx5`.
- Operation mix extracted from the file: 1 loads, 4 stores, 1 phi nodes, 5 GEPs, 2 arithmetic ops, 9 branches.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `A.must.write.20`, `compute.i.square`, `A.may.write.90`, `B.write.from.A`, `A.must.write.42`, `for.inc`, `for.end`.
- Conditional control-flow sites include conditional branch to `%A.must.write.20` or `%for.end`; conditional branch to `%B.write.from.A` or `%A.may.write.90`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt -S %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s -check-prefix=VALUE`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i32, ptr %A, i64 %indvars.iv` ; `store i32 20, ptr %arrayidx, align 4` ; `%arrayidx2 = getelementptr inbounds i32, ptr %A, i64 %indvars.iv` ; `store i32 90, ptr %arrayidx2, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Alias or may-write modeling can introduce over-approximation that changes dependence classes without changing source IR.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- This file has no direct `CHECK` lines detected, so the lit command itself or generated side effects are the main signal in the source text.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
