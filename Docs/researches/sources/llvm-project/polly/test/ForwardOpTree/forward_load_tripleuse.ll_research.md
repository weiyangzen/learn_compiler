# Research: sources/llvm-project/polly/test/ForwardOpTree/forward_load_tripleuse.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a positive or diagnostic ForwardOpTree case validating a specific forwarding pattern and the resulting SCoP access/use changes.
Source comments capture the scenario: `%val1 is used three times: Twice by its own operand tree of %val2 and once` `more by the store in %bodyB.` `Verify that we can handle multiple uses by the same instruction and uses` `in multiple statements as well.`.

## Important APIs/Data Structures
- Functions under test: `@func1` with return `void` and parameters `i32 %n, ptr noalias nonnull %A, ptr noalias nonnull %B, ptr noalias nonnull %C`; `@func2` with return `void` and parameters `i32 %n, ptr noalias nonnull %A, ptr noalias nonnull %B, ptr noalias nonnull %C`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`, `%C`, `%A_idx`, `%B_idx`, `%C_idx`.
- Operation mix extracted from the file: 8 loads, 9 stores, 2 phi nodes, 6 GEPs, 8 arithmetic ops, 12 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: Statistics {`; `CHECK:     Instructions copied: 1`; `CHECK:     Known loads forwarded: 2`; `CHECK:     Operand trees forwarded: 2`.

## Control Flow
- Basic-block order/significant labels: `entry`, `for`, `inc`, `exit`, `return`.
- Conditional control-flow sites include conditional branch to `%bodyA` or `%exit`.
- The test is intentionally compact, usually a single loop/SCoP region with entry, body, increment, and exit blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<optree>' -polly-print-optree -disable-output < %s | FileCheck %s -match-full-lines`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-passes=polly-custom<optree>'`, `-polly-print-optree`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with `polly-optree`/ForwardOpTree diagnostics and the SCoP access model that decides whether a value can replace a memory or scalar use.
- Forwarded values affect later simplification, DeLICM opportunities, and generated access relations.
- Representative memory-related IR lines: `%A_idx = getelementptr inbounds double, ptr %A, i32 %j` ; `%val1 = load double, ptr %A_idx` ; `%B_idx = getelementptr inbounds double, ptr %B, i32 %j` ; `store double %val1, ptr %B_idx`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 68 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
