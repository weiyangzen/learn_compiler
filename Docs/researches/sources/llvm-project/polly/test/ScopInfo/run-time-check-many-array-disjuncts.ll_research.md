# Research: sources/llvm-project/polly/test/ScopInfo/run-time-check-many-array-disjuncts.ll

## Purpose

Checks runtime-check generation limits when array accesses produce many disjuncts, expecting detection without full ScopInfo printing. The IR defines `_Z1fR1SS0_Ph`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=DETECT`, `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-NOT`, `DETECT`, `RUN`.
- This runtime checks test observes `Statements`, `Region`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `integer division or remainder`, `select expressions`, `calls`, `unreachable blocks`.
- the checks focus on whether the candidate SCoP is accepted, rejected, or reported without crashing.

## Control Flow

The loop nest creates alias-check or parameter-check pressure; the control path validates whether Polly prints a SCoP, detects only a region, or bails out at the configured threshold. The source comments describe the input shape as: A valid Scop would print the list of it's statements, we check that we do not see that list. Function Attrs: noreturn nounwind Function Attrs: nounwind readnone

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
- The file has 237 lines and defines 1 function(s): `_Z1fR1SS0_Ph`.
- Expected output mentions `Statements`, `Region`.
