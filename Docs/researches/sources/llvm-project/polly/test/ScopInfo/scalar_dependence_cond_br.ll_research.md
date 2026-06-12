# Research: sources/llvm-project/polly/test/ScopInfo/scalar_dependence_cond_br.ll

## Purpose

Checks scalar dependences feeding a conditional branch inside a loop. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK-NOT`, `RUN`.
- This scalar dependence test observes none visible in this file.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_for_cond`; memory references include `MemRef_cmp1`.

## Control Flow

Scalar values flow through PHIs, branches, or virtual scalar memory, and the checks confirm how those values become scalar reads/writes or virtual arrays. The source comments describe the input shape as: void f(int *A, int c, int d) { for (int i = 0; i < 1024; i++) if (c < i) A[i]++; }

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
- The file has 47 lines and defines 1 function(s): `f`.
