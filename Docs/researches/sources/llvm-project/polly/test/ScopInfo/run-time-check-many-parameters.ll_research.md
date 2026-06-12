# Research: sources/llvm-project/polly/test/ScopInfo/run-time-check-many-parameters.ll

## Purpose

Checks the bailout path for runtime alias checks with too many parameters. The IR defines `foo`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-NOT`, `FIXME`, `RUN`.
- This runtime checks test observes `Statements`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- memory references include `MemRef_B`.

## Control Flow

The loop nest creates alias-check or parameter-check pressure; the control path validates whether Polly prints a SCoP, detects only a region, or bails out at the configured threshold. The source comments describe the input shape as: A valid Scop would print the list of it's statements, we check that we do not see that list. FIXME: Handling this is an open problem, at the moment we just bail out. void foo(float *A, float *B, long p1,

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It guards the boundary between SCoP acceptance and runtime alias-check generation limits.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Runtime-check thresholds must avoid both compile-time blowups and missed valid SCoPs.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 129 lines and defines 1 function(s): `foo`.
- Expected output mentions `Statements`.
