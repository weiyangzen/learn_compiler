# Research: sources/llvm-project/polly/test/ScopInfo/reduction_simple_fp.ll

## Purpose

Compares floating-point reduction recognition with and without fast-math flags. The IR defines `f_no_fast_math`, `f_fast_math`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This reduction test observes `Reduction Type`, `Function:`.
- The relevant IR data structures are `PHI nodes`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- reduction classifications include `+`, `NONE`.

## Control Flow

The function enters one or more counted loops, loads a current value, combines it with an induction-dependent or memory-dependent operand, and stores the result; the checks decide whether this recurrence is a legal reduction. The source comments describe the input shape as: void f(float *sum) { for (int i = 0; i < 100; i++) *sum += 3.41 * i; }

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
- The file has 64 lines and defines 2 function(s): `f_no_fast_math`, `f_fast_math`.
- Expected output mentions `Reduction Type`, `Function:`.
