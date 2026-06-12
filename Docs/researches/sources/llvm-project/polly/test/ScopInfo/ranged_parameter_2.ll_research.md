# Research: sources/llvm-project/polly/test/ScopInfo/ranged_parameter_2.ll

## Purpose

Regresses assertion-sensitive modeling of range information for non-affine accesses with valid lower and upper bounds. The IR defines `zot`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-allow-nonaffine -polly-invariant-load-hoisting=true -debug < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `REQUIRES`, `RUN`.
- This range metadata test observes `Region`.
- The relevant IR data structures are `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

A loaded parameter with range metadata constrains loop or access behavior; the control flow is ordinary enough that the focus stays on parameter-context construction. The source comments describe the input shape as: REQUIRES: asserts This test case at some point caused an assertion when modeling a scop, due to use constructing an invalid lower and upper bound for the range of non-affine accesses.

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.
- lit feature requirements: `REQUIRES: asserts`.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It connects LLVM value range metadata to Polly parameter contexts.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Range metadata can be wrapping or non-convex, so simplifying it incorrectly may admit impossible or unsafe parameter contexts.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 37 lines and defines 1 function(s): `zot`.
- Expected output mentions `Region`.
- The test is gated by `REQUIRES: asserts`.
