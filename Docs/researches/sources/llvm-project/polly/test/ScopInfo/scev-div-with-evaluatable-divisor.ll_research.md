# Research: sources/llvm-project/polly/test/ScopInfo/scev-div-with-evaluatable-divisor.ll

## Purpose

Regresses SCEV division handling when the divisor can be evaluated to a constant by ScalarEvolution. The IR defines `cfft2`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-LABEL`, `CHECK-NEXT`, `RUN`.
- This SCoP modeling test observes `Domain`.
- The relevant IR data structures are `PHI nodes`, `stores`, `integer comparisons`, `integer division or remainder`.
- expected statements include `Stmt_for_body_i58`.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: Derived from test-suite/SingleSource/UnitTests/Vector/SSE/sse.stepfft.c The values %mul.i44 is simplified to constant 4 by ScalarEvolution, but SCEVAffinator used to check whether the sdiv's argument was constant. Function Attrs: nounwind uwtable

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It provides a regression fixture for ScopInfo's domain, context, and access-relation printers.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- The test is sensitive to Polly's exact legality boundary for valid versus rejected SCoPs.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 58 lines and defines 1 function(s): `cfft2`.
- Expected output mentions `Domain`.
