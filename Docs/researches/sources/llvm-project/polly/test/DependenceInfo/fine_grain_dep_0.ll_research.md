# Research: sources/llvm-project/polly/test/DependenceInfo/fine_grain_dep_0.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `REF:      RAW dependences:` `REF-NEXT:     [N] -> { [Stmt_for_body[i0] -> MemRef_b[]] -> [Stmt_for_body[6 + i0] -> MemRef_b[]] : 0 <= i0 <= -13 + N; Stmt_for_body[i0] -> Stmt_for_body[6 ...` `REF-NEXT: WAR dependences:` `REF-NEXT:     {  }`.

## Important APIs/Data Structures
- Functions under test: `@test` with return `void` and parameters `ptr %a, ptr %b, i64 %N`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%a`, `%b`, `%arrayidx`, `%arrayidx2`, `%arrayidx4`, `%arrayidx8`.
- Operation mix extracted from the file: 2 loads, 2 stores, 1 phi nodes, 4 GEPs, 5 arithmetic ops, 4 branches.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=value-based -polly-dependences-analysis-level=reference-wise -disable-output < %s | FileCheck %s --check-prefix=REF` | `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<deps>' -polly-print-deps -polly-dependences-analysis-type=value-based -polly-dependences-analysis-level=access-wise -disable-output < %s | FileCheck %s --check-prefix=ACC`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-polly-dependences-analysis-type=value-based`, `-polly-dependences-analysis-level=reference-wise`, `-disable-output`, `-polly-dependences-analysis-level=access-wise`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%arrayidx = getelementptr inbounds i8, ptr %a, i64 %sub` ; `%0 = load i8, ptr %arrayidx, align 1` ; `%arrayidx2 = getelementptr inbounds i8, ptr %a, i64 %i.0` ; `store i8 %conv1, ptr %arrayidx2, align 1`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- This file has no direct `CHECK` lines detected, so the lit command itself or generated side effects are the main signal in the source text.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
