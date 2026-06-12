# Research: sources/llvm-project/polly/test/ScopInfo/reduction_multiple_different_operators.ll

## Purpose

Rejects a reduction candidate that multiplies and then adds the same stored value across one loop. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This reduction test observes `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `loads`, `stores`, `integer comparisons`.
- reduction classifications include `NONE`.

## Control Flow

The function enters one or more counted loops, loads a current value, combines it with an induction-dependent or memory-dependent operand, and stores the result; the checks decide whether this recurrence is a legal reduction. The source comments describe the input shape as: Should not be identified as reduction as there are different operations involved on sum (multiplication followed by addition) void f(int *restrict sum) { for (int i = 0; i < 1024; i++) { *sum = (*sum * 5) + 25;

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
- The file has 37 lines and defines 1 function(s): `f`.
- Expected output mentions `Reduction Type`.
