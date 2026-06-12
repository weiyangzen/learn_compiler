# Research: sources/llvm-project/polly/test/ScopInfo/read-only-scalars.ll

## Purpose

Compares ScopInfo output with and without scalar modeling to ensure read-only scalar accesses are classified consistently. The IR defines `foo`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-analyze-read-only-scalars=false '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-analyze-read-only-scalars=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=SCALARS`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-NOT`, `RUN`, `SCALARS`.
- This scalar dependence test observes `ReadAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- expected statements include `Stmt_stmt1`; memory references include `MemRef_scalar`, `MemRef_scalar2`; reduction classifications include `NONE`.

## Control Flow

Scalar values flow through PHIs, branches, or virtual scalar memory, and the checks confirm how those values become scalar reads/writes or virtual arrays.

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
- The file has 36 lines and defines 1 function(s): `foo`.
- Expected output mentions `ReadAccess`, `Reduction Type`.
