# Research: sources/llvm-project/polly/test/DependenceInfo/may_writes_do_not_block_must_writes_for_war.ll

## Purpose
This LLVM IR lit test exercises Polly dependence analysis and its printed RAW/WAR/WAW/reduction summaries for a targeted memory-access pattern.
It focuses on may-write dependence modeling and whether may writes interact correctly with must writes.
Source comments capture the scenario: `Verify that the presence of a may-write (S1) between a read (S0) and a` `must-write (S2) does not block the generation of RAW dependences. This makes` `sure that we capture as many RAW dependences as possible.` `For this example, we want both (S0(Read) -> S1 (May-Write)) as well as`.

## Important APIs/Data Structures
- Functions under test: `@f` with return `void` and parameters `ptr %sum, ptr %A, ptr %B, ptr %out`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%sum`, `%A`, `%B`, `%out`.
- Operation mix extracted from the file: 4 loads, 3 stores, 1 phi nodes, 7 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: WAR dependences:`; `CHECK-NEXT:     { Stmt_S0[i0] -> Stmt_if_end__TO__S2[i0] : 0 < i0 <= 2; Stmt_S0[i0] -> Stmt_S2[i0] : 0 < i0 <= 2 }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for.cond`, `for.body`, `S0`, `if.end`, `S1`, `S2`, `for.inc`, `for.end`.
- Conditional control-flow sites include conditional branch to `%for.body` or `%for.end`; conditional branch to `%if.end` or `%S0`; conditional branch to `%S2` or `%S1`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<deps>' -polly-print-deps -disable-output < %s | FileCheck %s`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<deps>'`, `-polly-print-deps`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with Polly dependence printing and reduction recognition, including RAW/WAR/WAW, may-write, must-write, and privatization dependence classes.
- The result influences legality for transformations such as parallelization, reduction handling, and schedule changes.
- Representative memory-related IR lines: `%tmp = load i32, ptr %sum, align 4` ; `%tmp1 = load i32, ptr %out, align 4` ; `store i32 %add, ptr %out, align 4` ; `%tmp2 = load i32, ptr %A, align 4`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Alias or may-write modeling can introduce over-approximation that changes dependence classes without changing source IR.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 2 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
