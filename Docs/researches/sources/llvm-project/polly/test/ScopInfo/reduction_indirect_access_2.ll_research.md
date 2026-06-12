# Research: sources/llvm-project/polly/test/ScopInfo/reduction_indirect_access_2.ll

## Purpose

Ensures the load from the index array is not itself tagged as part of the reduction access. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-allow-nonaffine < %s | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This reduction test observes `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- memory references include `MemRef_A`, `MemRef_INDICES`; reduction classifications include `+`, `NONE`.

## Control Flow

The function enters one or more counted loops, loads a current value, combines it with an induction-dependent or memory-dependent operand, and stores the result; the checks decide whether this recurrence is a legal reduction. The source comments describe the input shape as: Validate that the accesses to INDICES[i] is not part of a reduction. void f(double *restrict A, int *restrict INDICES, int N) { for (int i = 0; i < N; i++) { A[INDICES[i]] += N; INDICES[i] += N;

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It is an integration point between ScopInfo access classification and later dependence/reduction-aware transformations.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Over-eager reduction detection can mark unsafe recurrences as reductions; overly conservative detection can lose optimization opportunities.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 50 lines and defines 1 function(s): `f`.
- Expected output mentions `Reduction Type`.
