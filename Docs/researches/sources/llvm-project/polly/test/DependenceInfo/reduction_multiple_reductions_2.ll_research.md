# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_multiple_reductions_2.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `These are the important RAW dependences, as they need to originate/end in only one iteration:` `  Stmt_S1[i0, 1023] -> Stmt_S2[i0, o1]` `  Stmt_S1[i0, i1] -> Stmt_S2[i0, 0]` `These are the important WAW dependences, as they need to originate/end in only one iteration:`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr noalias %red`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%red`.
- Operation mix extracted from the file: 4 loads, 4 stores, 3 phi nodes, 13 arithmetic ops, 16 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      RAW dependences:`; `CHECK-NEXT:     { Stmt_S1[i0, 1023] -> Stmt_S2[i0, o1] : 0 <= i0 <= 1023 and 0 < o1 <= 1023; Stmt_S1[i0, i1] -> Stmt_S2[i0, 0] : 0 <= i0 <= 1023 and 0 <= i1 <= 1023; Stmt_S2[i0,...`; `CHECK-NEXT: WAR dependences:`; `CHECK-NEXT: WAW dependences:`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `S0`, `for.cond1`, `for.body3`, `S1`, `for.inc`, `for.end`, `for.cond6`, `for.body8`, `S2`, `for.inc10`, `for.end12`, `S3`, `for.inc15`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end17`; conditional branch to `%for.body3` or `%for.end`; conditional branch to `%for.body8` or `%for.end12`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%tmp = load i32, ptr %red, align 4` ; `store i32 %add, ptr %red, align 4` ; `%tmp3 = load i32, ptr %red, align 4` ; `store i32 %mul4, ptr %red, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
