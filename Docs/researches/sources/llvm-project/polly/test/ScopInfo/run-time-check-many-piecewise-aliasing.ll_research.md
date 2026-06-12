# Research: sources/llvm-project/polly/test/ScopInfo/run-time-check-many-piecewise-aliasing.ll

## Purpose

Ensures many piecewise aliasing disjuncts can still produce an allowed SCoP under the configured runtime-check limits. The IR defines `func`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=DETECT`, `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `DETECT`, `RUN`.
- This runtime checks test observes `Region`, `Function:`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `select expressions`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The loop nest creates alias-check or parameter-check pressure; the control path validates whether Polly prints a SCoP, detects only a region, or bails out at the configured threshold. The source comments describe the input shape as: Check that this SCoP is allowed, even though the number of disjunct memory accesses of A is 11, greater than RunTimeChecksMaxAccessDisjuncts.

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
- The file has 108 lines and defines 1 function(s): `func`.
- Expected output mentions `Region`, `Function:`.
