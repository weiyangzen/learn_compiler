# Research: sources/llvm-project/polly/test/ScopInfo/ranged_parameter_wrap_2.ll

## Purpose

Stress-tests fast context construction when many wrapping range constraints would otherwise explode into many non-convex pieces. The IR defines `jd`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This range metadata test observes `Context`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

A loaded parameter with range metadata constrains loop or access behavior; the control flow is ordinary enough that the focus stays on parameter-context construction. The source comments describe the input shape as: Check that the context is built fast and does not explode due to us combining a large number of non-convex ranges. Instead, after a certain time, we store range information with reduced precision. void jd(int *A, int *p /* in [256, 0) */) { for (int i = 0; i < 1024; i++)

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It connects LLVM value range metadata to Polly parameter contexts.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Range metadata can be wrapping or non-convex, so simplifying it incorrectly may admit impossible or unsafe parameter contexts.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 207 lines and defines 1 function(s): `jd`.
- Expected output mentions `Context`.
