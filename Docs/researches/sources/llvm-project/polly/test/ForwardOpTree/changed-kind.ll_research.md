# Research: sources/llvm-project/polly/test/ForwardOpTree/changed-kind.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a positive or diagnostic ForwardOpTree case validating a specific forwarding pattern and the resulting SCoP access/use changes.
Source comments capture the scenario: `In the code below, %0 is known to be equal to the content of @c (constant 0).` `Thus, in order to save a scalar dependency, forward-optree replaces` `the use of %0 in Stmt_lor_end93 by a load from @c by changing the` `access find from a scalar access to a array accesses.`.

## Important APIs/Data Structures
- Functions under test: `@func` with return `void` and parameters `none`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Operation mix extracted from the file: 1 loads, 1 stores, 1 phi nodes, 5 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: Statistics {`; `CHECK:     Reloads: 0`; `CHECK: }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `while.cond.loopexit`, `lor.end`, `lor.end.thread`, `lor.rhs87`, `lor.end93`.
- Conditional control-flow sites include conditional branch to `%lor.rhs87` or `%lor.end.thread`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<optree>' -polly-print-optree -disable-output < %s | FileCheck %s -match-full-lines`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<optree>'`, `-polly-print-optree`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with `polly-optree`/ForwardOpTree diagnostics and the SCoP access model that decides whether a value can replace a memory or scalar use.
- Forwarded values affect later simplification, DeLICM opportunities, and generated access relations.
- Representative memory-related IR lines: `store i64 %0, ptr @c, align 8`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 3 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
