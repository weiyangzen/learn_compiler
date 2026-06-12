# Research: sources/llvm-project/polly/test/ScopInfo/reduction_multiple_simple_binary.ll

## Purpose

Checks several simple binary reductions in one loop, including independent scalar variables before and after the main chain. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt -aa-pipeline=basic-aa %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This reduction test observes `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_for_body`; memory references include `MemRef_A`, `MemRef_first`, `MemRef_last`, `MemRef_middle`, `MemRef_prod`, `MemRef_sum`; reduction classifications include `*`, `+`, `NONE`.

## Control Flow

The function enters one or more counted loops, loads a current value, combines it with an induction-dependent or memory-dependent operand, and stores the result; the checks decide whether this recurrence is a legal reduction. The source comments describe the input shape as: int first, sum, middle, prod, last; void f(int * restrict A) { int i; for (int i = 0; i < 100; i++) { first = A[i+1] + A[i];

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
- The file has 98 lines and defines 1 function(s): `f`.
- Expected output mentions `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
