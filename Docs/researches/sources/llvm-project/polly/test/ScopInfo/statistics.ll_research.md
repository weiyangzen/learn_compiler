# Research: sources/llvm-project/polly/test/ScopInfo/statistics.ll

## Purpose

Checks ScopInfo statistics over one-, two-, three-, and four-dimensional loop nests. The IR defines `foo_1d`, `foo_2d`, `foo_3d`, `foo_4d`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -stats -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-DAG`, `REQUIRES`, `RUN`.
- This SCoP modeling test observes none visible in this file.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: REQUIRES: asserts void foo_1d(float *A) { for (long i = 0; i < 1024; i++) A[i] += i; }

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.
- LLVM statistics support in an asserts-enabled build.
- lit feature requirements: `REQUIRES: asserts`.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It provides a regression fixture for ScopInfo's domain, context, and access-relation printers.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- The test is sensitive to Polly's exact legality boundary for valid versus rejected SCoPs.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 241 lines and defines 4 function(s): `foo_1d`, `foo_2d`, `foo_3d`, `foo_4d`.
- The test is gated by `REQUIRES: asserts`.
