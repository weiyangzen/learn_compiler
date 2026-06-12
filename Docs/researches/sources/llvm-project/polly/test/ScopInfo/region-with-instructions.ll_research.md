# Research: sources/llvm-project/polly/test/ScopInfo/region-with-instructions.ll

## Purpose

Exercises SCoP region modeling when the selected region contains instructions in entry/exit-shaped basic blocks. The IR defines `quux`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-print-instructions -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `RUN`.
- This SCoP modeling test observes `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `MayWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_bb46`, `Stmt_bb48__TO__bb56`; memory references include `MemRef_A`, `MemRef_tmp47`; reduction classifications include `NONE`.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior.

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
- The file has 71 lines and defines 1 function(s): `quux`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `MayWriteAccess`, `Reduction Type`.
