# Research: sources/llvm-project/polly/test/ScopInfo/run-time-check-read-only-arrays.ll

## Purpose

Verifies runtime alias groups exclude or treat read-only arrays correctly in a simple triad loop. The IR defines `foo`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This runtime checks test observes `Alias Groups`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The loop nest creates alias-check or parameter-check pressure; the control path validates whether Polly prints a SCoP, detects only a region, or bails out at the configured threshold. The source comments describe the input shape as: void foo(float *A, float *B, float *C, long N) { for (long i = 0; i < N; i++) C[i] = A[i] + B[i]; } This test case verifies that we do not create run-time checks for two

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
- The file has 33 lines and defines 1 function(s): `foo`.
- Expected output mentions `Alias Groups`.
