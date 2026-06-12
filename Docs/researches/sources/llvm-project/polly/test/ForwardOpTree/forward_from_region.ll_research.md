# Research: sources/llvm-project/polly/test/ForwardOpTree/forward_from_region.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a positive or diagnostic ForwardOpTree case validating a specific forwarding pattern and the resulting SCoP access/use changes.
Source comments capture the scenario: `Move instructions from region statements.` `for (int j = 0; j < n; j += 1) {` `bodyA:` `  double val = 21.0 + 21.0;`.

## Important APIs/Data Structures
- Functions under test: `@func` with return `void` and parameters `i32 %n, ptr noalias nonnull %A`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`.
- Operation mix extracted from the file: 3 stores, 1 phi nodes, 4 arithmetic ops, 8 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      Statistics {`; `CHECK:     Instructions copied: 1`; `CHECK:     Known loads forwarded: 0`; `CHECK:     Read-only accesses copied: 0`.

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
- Representative memory-related IR lines: `store double 42.0, ptr %A` ; `store double %val, ptr %A`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 25 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
