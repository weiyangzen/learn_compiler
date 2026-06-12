# Research: sources/llvm-project/polly/test/DependenceInfo/sequential_loops.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `VALUE:      RAW dependences:` `VALUE-NEXT:          {  }` `VALUE-NEXT:      WAR dependences:` `VALUE-NEXT:          {  }`.

## Important APIs/Data Structures
- Functions under test: `@sequential_writes` with return `void` and parameters `none`; `@read_after_writes` with return `void` and parameters `none`; `@write_after_read` with return `void` and parameters `none`; `@parametric_offset` with return `void` and parameters `i64 %p`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%arrayidx.1`, `%arrayidx.2`, `%arrayidx.3`, `%B`, `%arrayidx.3.a`, `%arrayidx.3.b`, `%arrayidx.1.a`, `%arrayidx.1.b`, `%arrayidx.2.a`.
- Operation mix extracted from the file: 3 loads, 11 stores, 11 phi nodes, 14 GEPs, 12 arithmetic ops, 22 branches.

## Control Flow
- Basic-block order/significant labels: `entry`, `S1`, `exit.1`, `S2`, `exit.2`, `S3`, `exit.3`.
- Conditional control-flow sites include conditional branch to `%S1` or `%exit.1`; conditional branch to `%S2` or `%exit.2`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt -S %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=value-based -disable-output < %s | FileCheck %s -check-prefix=VALUE` | `opt -S %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=memory-based -disable-output < %s | FileCheck %s -check-prefix=MEMORY` | `opt -S %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=value-based -polly-dependences-analysis-level=access-wise -disable-output < %s | FileCheck %s -check-prefix=VALUE_ACCESS`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-polly-dependences-analysis-type=value-based`, `-disable-output`, `-polly-dependences-analysis-type=memory-based`, `-polly-dependences-analysis-level=access-wise`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx.1 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.1` ; `store i32 2, ptr %arrayidx.1` ; `%arrayidx.2 = getelementptr [200 x i32], ptr %A, i64 0, i64 %indvar.2` ; `store i32 5, ptr %arrayidx.2`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- This file has no direct `CHECK` lines detected, so the lit command itself or generated side effects are the main signal in the source text.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
