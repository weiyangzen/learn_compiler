# Research: sources/llvm-project/polly/test/ForwardOpTree/forward_into_region_redundant_use.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a positive or diagnostic ForwardOpTree case validating a specific forwarding pattern and the resulting SCoP access/use changes.

## Important APIs/Data Structures
- Functions under test: `@foo` with return `void` and parameters `ptr %A, i32 %p, ptr %B`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`.
- Operation mix extracted from the file: 5 loads, 2 stores, 6 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK:      After statements {`; `CHECK-NEXT:     Stmt_next`; `CHECK-NEXT:             ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `CHECK-NEXT:                 [p] -> { Stmt_next[] -> MemRef_A[0] };`.

## Control Flow
- Basic-block order/significant labels: `start`, `branch`, `next`, `nonaffine`, `a`, `b`, `end`.
- Conditional control-flow sites include conditional branch to `%next` or `%end`; conditional branch to `%a` or `%b`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<optree>' -polly-print-optree -disable-output < %s | FileCheck %s -match-full-lines`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-invariant-load-hoisting=true`, `-passes=polly-custom<optree>'`, `-polly-print-optree`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with `polly-optree`/ForwardOpTree diagnostics and the SCoP access model that decides whether a value can replace a memory or scalar use.
- Forwarded values affect later simplification, DeLICM opportunities, and generated access relations.
- Representative memory-related IR lines: `%val = load float, ptr %A` ; `store float %val, ptr %A` ; `store float 1.0, ptr %A`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 26 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
