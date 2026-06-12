# Research: sources/llvm-project/polly/test/ForwardOpTree/noforward_load_conditional.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a negative ForwardOpTree case where forwarding must be withheld because legality, completeness, or quota conditions are not met.
Source comments capture the scenario: `B[j] is overwritten by at least one statement between the` `definition of %val and its use. Hence, it cannot be forwarded.` `for (int j = 0; j < n; j += 1) {` `bodyA:`.

## Important APIs/Data Structures
- Functions under test: `@func` with return `void` and parameters `i32 %n, ptr noalias nonnull %A, ptr noalias nonnull %B`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`, `%B_idx`, `%A_idx`.
- Operation mix extracted from the file: 1 loads, 2 stores, 1 phi nodes, 2 GEPs, 1 arithmetic ops, 7 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: ForwardOpTree executed, but did not modify anything`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for`, `inc`, `exit`, `return`.
- Conditional control-flow sites include conditional branch to `%bodyA` or `%exit`; conditional branch to `%bodyA_true` or `%bodyB`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly '-passes=polly-custom<optree>' -polly-print-optree -disable-output < %s | FileCheck %s -match-full-lines`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-passes=polly-custom<optree>'`, `-polly-print-optree`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with `polly-optree`/ForwardOpTree diagnostics and the SCoP access model that decides whether a value can replace a memory or scalar use.
- Forwarded values affect later simplification, DeLICM opportunities, and generated access relations.
- Representative memory-related IR lines: `%B_idx = getelementptr inbounds double, ptr %B, i32 %j` ; `%val = load double, ptr %B_idx` ; `store double 0.0, ptr %B_idx` ; `%A_idx = getelementptr inbounds double, ptr %A, i32 %j`.

## Risks
- The regression can fail by becoming too permissive and transforming a case that the test expects to reject or skip.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 1 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
