# Research: sources/llvm-project/polly/test/DependenceInfo/different_schedule_dimensions.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It targets the Polly behavior named by the file stem and encodes the expected pass output with FileCheck.
Source comments capture the scenario: `FUNC: RAW dependences:` `FUNC-NEXT:   { Stmt_bb9[0] -> Stmt_bb10[0]; [Stmt_bb9[0] -> Stmt_bb9_Write0[]] -> [Stmt_bb10[0] -> Stmt_bb10_Read0[]] }` `FUNC-NEXT: WAR dependences:` `FUNC-NEXT:   { Stmt_bb3[0] -> Stmt_bb10[0]; [Stmt_bb3[0] -> Stmt_bb3_Read0[]] -> [Stmt_bb10[0] -> Stmt_bb10_Write1[]] }`.

## Important APIs/Data Structures
- Functions under test: `@hoge` with return `void` and parameters `i32 %arg, ptr %arg1`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%arg1`, `%tmp12`.
- Operation mix extracted from the file: 1 loads, 2 stores, 2 phi nodes, 1 GEPs, 2 arithmetic ops, 7 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: RAW dependences:`; `CHECK:   { Stmt_bb9[0] -> Stmt_bb10[0] }`; `CHECK: WAR dependences:`; `CHECK:   { Stmt_bb3[0] -> Stmt_bb10[0] }`.

## Control Flow
- Basic-block order/significant labels: `bb`, `bb2`, `bb3`, `bb8`, `bb9`, `bb10`, `bb15`, `bb16`.
- Conditional control-flow sites include conditional branch to `%bb8` or `%bb9`; conditional branch to `%bb3` or `%bb15`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt -S %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%tmp6 = load double, ptr %arg1, align 8` ; `store double %tmp7, ptr %arg1, align 8` ; `%tmp12 = getelementptr inbounds [1024 x double], ptr %arg1, i64 %tmp, i64 0` ; `store double %tmp11, ptr %tmp12, align 8`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 8 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
