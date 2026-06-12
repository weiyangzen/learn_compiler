# Research: sources/llvm-project/polly/test/ScopInfo/phi_scalar_simple_2.ll

## Purpose

Validates basic-block-granularity SCoP modeling for nested loops whose scalar `x` is carried through PHI nodes and conditionally updated from `A[i]`. The IR defines `jd`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This scalar dependence test observes `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `loads`, `stores`, `integer comparisons`.
- expected statements include `Stmt_for_body`, `Stmt_for_body3`, `Stmt_for_cond`, `Stmt_for_cond1`, `Stmt_for_inc`, `Stmt_for_inc5`, plus 2 more; memory references include `MemRef_A`, `MemRef_x_addr_0`, `MemRef_x_addr_0__phi`, `MemRef_x_addr_1`, `MemRef_x_addr_1__phi`, `MemRef_x_addr_2`, plus 1 more; reduction classifications include `NONE`.

## Control Flow

Scalar values flow through PHIs, branches, or virtual scalar memory, and the checks confirm how those values become scalar reads/writes or virtual arrays. The source comments describe the input shape as: int jd(int *restrict A, int x, int N, int c) { for (int i = 0; i < N; i++) for (int j = 0; j < N; j++) if (i < c) x += A[i];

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
- The file has 143 lines and defines 1 function(s): `jd`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`.
