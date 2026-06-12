# Research: sources/llvm-project/polly/test/DependenceInfo/do_pluto_matmult.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.

## Important APIs/Data Structures
- Functions under test: `@do_pluto_matmult` with return `void` and parameters `none`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%arrayidx5`, `%arrayidx13`, `%arrayidx22`.
- Operation mix extracted from the file: 3 loads, 1 stores, 3 phi nodes, 3 GEPs, 11 arithmetic ops, 9 branches.

## Control Flow
- Basic-block order/significant labels: `entry`, `do.body`, `do.body1`, `do.body2`, `do.cond`, `do.end`, `do.cond36`, `do.end39`, `do.cond42`, `do.end45`.
- Conditional control-flow sites include conditional branch to `%do.body2` or `%do.end`; conditional branch to `%do.body1` or `%do.end39`; conditional branch to `%do.body` or `%do.end45`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=value-based -disable-output < %s | FileCheck %s -check-prefix=VALUE` | `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=memory-based -disable-output < %s | FileCheck %s -check-prefix=MEMORY`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-polly-dependences-analysis-type=value-based`, `-disable-output`, `-polly-dependences-analysis-type=memory-based`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx5 = getelementptr [36 x [49 x double]], ptr @C, i64 0, i64 %indvar3, i64 %indvar1 ; <ptr> [#uses=2]` ; `%arrayidx13 = getelementptr [36 x [49 x double]], ptr @A, i64 0, i64 %indvar3, i64 %indvar ; <ptr> [#uses=1]` ; `%arrayidx22 = getelementptr [36 x [49 x double]], ptr @B, i64 0, i64 %indvar, i64 %indvar1 ; <ptr> [#uses=1]` ; `%tmp6 = load double, ptr %arrayidx5                 ; <double> [#uses=1]`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- This file has no direct `CHECK` lines detected, so the lit command itself or generated side effects are the main signal in the source text.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
