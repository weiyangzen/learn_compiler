# Research: sources/llvm-project/polly/test/DependenceInfo/reduction_simple_iv_debug_wrapped_dependences.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on reduction dependences and how they are separated from ordinary RAW/WAR/WAW or privatization dependences.
Source comments capture the scenario: `REQUIRES: asserts` `void f(int* sum) {` `  for (int i = 0; i <= 100; i++)` `    sum += i * 3;`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr %sum`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%sum`.
- Operation mix extracted from the file: 1 loads, 1 stores, 1 phi nodes, 7 arithmetic ops, 4 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Read: { [Stmt_for_cond[i0] -> MemRef_sum[0{{\]\]}} -> MemRef_sum[0] : 0 <= i0 <= 100 }`; `CHECK-NEXT: Write: { [Stmt_for_cond[i0] -> MemRef_sum[0{{\]\]}} -> MemRef_sum[0] : 0 <= i0 <= 100 }`; `CHECK-NEXT: MayWrite: {  }`; `CHECK:      Wrapped Dependences:`.

## Control Flow
- Basic-block order/significant labels: `entry`, `entry.split1`, `entry.split`, `for.cond`, `for.end`.
- Conditional control-flow sites include conditional branch to `%for.cond` or `%for.end`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -debug-only=polly-dependence -disable-output < %s 2>&1 | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-debug-only=polly-dependence`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%sum.reload = load i32, ptr %sum` ; `store i32 %add, ptr %sum`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Reduction recognition is sensitive to PHI placement, loop-carried values, and escaping intermediate stores.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 55 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
