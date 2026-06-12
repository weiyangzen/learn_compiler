# Research: sources/llvm-project/polly/test/ScopInfo/scalar_to_array.ll

## Purpose

Tests conversion of scalar dependences to virtual arrays across empty, intra-SCoP, and use-after-SCoP cases. The IR defines `empty`, `array_access`, `intra_scop_dep`, `use_after_scop`, plus 1 more.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`, `RUN: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`, `CHECK-NOT`, `RUN`.
- This scalar dependence test observes `ReadAccess`, `MustWriteAccess`, `Reduction Type`, `Function:`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`, `floating-point arithmetic`.
- expected statements include `Stmt_for_body`, `Stmt_for_body_a`, `Stmt_for_body_b`; memory references include `MemRef_A`, `MemRef_scalar`, `MemRef_scalar_s2a`; reduction classifications include `NONE`.

## Control Flow

Scalar values flow through PHIs, branches, or virtual scalar memory, and the checks confirm how those values become scalar reads/writes or virtual arrays. The source comments describe the input shape as: ModuleID = 'scalar_to_array.ll' Terminating loops without side-effects will be optimized away, hence detecting a scop would be pointless. Function Attrs: nounwind Function Attrs: nounwind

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
- The file has 195 lines and defines 5 function(s): `empty`, `array_access`, `intra_scop_dep`, `use_after_scop`, `before_scop`.
- Expected output mentions `ReadAccess`, `MustWriteAccess`, `Reduction Type`, `Function:`.
