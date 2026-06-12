# Research: sources/llvm-project/polly/test/ForwardOpTree/jacobi-1d.ll

## Purpose
This LLVM IR lit test exercises Polly ForwardOpTree by checking whether definitions, loads, stores, or synthesized expressions can be forwarded into users.
It is a positive or diagnostic ForwardOpTree case validating a specific forwarding pattern and the resulting SCoP access/use changes.

## Important APIs/Data Structures
- Functions under test: `@kernel_jacobi_1d` with return `internal fastcc void` and parameters `ptr noalias nocapture %A, ptr noalias nocapture %B`.
- IR structures used as the test API: basic blocks, `phi` nodes, `br` terminators, `load`/`store` operations, and `getelementptr` address calculations as present in the source.
- Pointer-like operands and memory bases visible in signatures/accesses: `%A`, `%B`, `%arrayidx6.phi.trans.insert`, `%arrayidx9`, `%arrayidx12`, `%arrayidx21.phi.trans.insert`.
- Operation mix extracted from the file: 8 loads, 2 stores, 12 phi nodes, 4 GEPs, 16 arithmetic ops, 6 branches.
- FileCheck directives form the expected-output contract; representative checks include `CHECK: Statistics {`; `CHECK:     Operand trees forwarded: 2`; `CHECK:     Statements with forwarded operand trees: 1`; `CHECK: }`.

## Control Flow
- Basic-block order/significant labels: `entry`, `entry.split`, `for.body`, `for.body3`, `for.end`, `for.inc33`, `for.end35`.
- Conditional control-flow sites include conditional branch to `%for.end` or `%for.body3`; conditional branch to `%for.end35` or `%for.body`.
- The test models a loop nest or multi-block SCoP; loop-carried values are represented with `phi` nodes and backedges in the labeled blocks.

## Dependencies
- Lit commands: `opt %loadNPMPolly -polly-stmt-granularity=bb -polly-optree-normalize-phi=true '-passes=polly-custom<optree>' -polly-print-optree -disable-output < %s | FileCheck %s -match-full-lines`.
- External test tools/macros referenced by the source: `opt`, `FileCheck`.
- Polly/LLVM pass flags in scope: `-polly-stmt-granularity=bb`, `-polly-optree-normalize-phi=true`, `-passes=polly-custom<optree>'`, `-polly-print-optree`, `-disable-output`.
- Semantic dependencies are LLVM IR correctness, Polly SCoP detection, isl-backed schedule/access modeling, and the pass named by the containing test directory.

## Integration Points
- Integrates with `polly-optree`/ForwardOpTree diagnostics and the SCoP access model that decides whether a value can replace a memory or scalar use.
- Forwarded values affect later simplification, DeLICM opportunities, and generated access relations.
- Representative memory-related IR lines: `%arrayidx6.phi.trans.insert = getelementptr inbounds double, ptr %A, i64 1` ; `%arrayidx21.phi.trans.insert = getelementptr inbounds double, ptr %B, i64 1` ; `%.pre = load double, ptr %A, align 8, !tbaa !6` ; `%.pre10 = load double, ptr %arrayidx6.phi.trans.insert, align 8, !tbaa !6`.

## Risks
- The regression can fail by becoming too conservative and no longer producing the expected Polly diagnostic or transformed access relation.
- Opaque-pointer LLVM IR syntax and Polly pass-pipeline spelling must stay aligned with the test harness.

## Test/Build Signals
- Primary signal is the embedded `RUN:` line executed by LLVM lit; it pipes this file through `opt` with Polly loaded and validates output with `FileCheck` where present.
- There are 44 FileCheck assertion lines; these are the pass/fail oracle for diagnostics or printed Polly structures.
- A focused validation command would run this single `.ll` test under the LLVM/Polly lit configuration rather than building unrelated project components.
