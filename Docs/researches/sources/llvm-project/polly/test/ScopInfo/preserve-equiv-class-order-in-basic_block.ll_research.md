# Research: sources/llvm-project/polly/test/ScopInfo/preserve-equiv-class-order-in-basic_block.ll

## Purpose

Checks that access equivalence classes inside one basic block retain a stable order in ScopInfo output. The IR defines `func`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-stmt-granularity=scalar-indep -polly-print-instructions '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This SCoP modeling test observes `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_for_end`, `Stmt_for_end_a`; memory references include `MemRef_conv`, `MemRef_e`, `MemRef_tobool`; reduction classifications include `NONE`.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: Function Attrs: nounwind uwtable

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
- The file has 94 lines and defines 1 function(s): `func`.
- Expected output mentions `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
