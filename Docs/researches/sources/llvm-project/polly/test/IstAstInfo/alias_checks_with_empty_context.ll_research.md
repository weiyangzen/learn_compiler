# Research: sources/llvm-project/polly/test/IstAstInfo/alias_checks_with_empty_context.ll

## Purpose
This LLVM IR lit test exercises Polly IslAstInfo, especially AST parallelism and alias metadata decisions emitted from a SCoP.
It checks alias-check generation when the SCoP context can be empty or constrained.

## Important APIs/Data Structures
- Functions under test: `@hoge` with return `void` and parameters `none`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%tmp3`, `%tmp`.
- Operation mix extracted from the file: 1 loads, 3 stores, 4 phi nodes, 1 arithmetic ops, 11 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: if (1 && (&MemRef_tmp3[1] <= &MemRef_global_1[0] || &MemRef_global_1[1] <= &MemRef_tmp3[0]) && (&MemRef_tmp[1] <= &MemRef_global_1[0] || &MemRef_global_1[1] <= &MemRef_tm...`; `CHECK:            for (int c0 = 0; c0 <= 64; c0 += 1) {`; `CHECK-NEXT:         Stmt_bb7(c0);`; `CHECK-NEXT:         Stmt_bb10(c0);`.

## Control Flow
- Basic-block order/significant labels: `bb`, `bb1`, `bb6`, `bb7`, `bb10`, `bb13`, `bb15`, `bb16`, `bb17`, `bb18`, `bb19`.
- Conditional control-flow sites include conditional branch to `%bb13` or `%bb7`; conditional branch to `%bb15` or `%bb16`; conditional branch to `%bb19` or `%bb18`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<ast>'`, `-polly-print-ast`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with IslAstInfo and OpenMP/alias-analysis reporting, validating how Polly describes generated AST properties.
- The output is consumed by FileCheck as a stable contract for parallel loop classification or alias-check emission.
- Representative memory-related IR lines: `store i32 2, ptr %tmp3, align 4` ; `%tmp9 = load i8, ptr %tmp, align 8` ; `store i32 undef, ptr @global.1, align 4` ; `store i8 0, ptr %tmp, align 8`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Alias or may-write modeling can introduce over-approximation that changes dependence classes without changing source IR.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 7 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
