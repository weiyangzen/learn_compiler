# Research: sources/llvm-project/polly/test/ScopInfo/simple_loop_2.ll

## Purpose

Second baseline simple-loop variant checking equivalent affine domain and access modeling. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This simple loop test observes `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `Reduction Type`, `Context`, `Assumed Context`, `Arrays`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `stores`, `integer comparisons`.
- expected statements include `Stmt_bb`; memory references include `MemRef_a`; reduction classifications include `NONE`.

## Control Flow

The IR presents a focused SCoP candidate and uses FileCheck to pin down the produced context, statements, accesses, remarks, or rejection behavior. The source comments describe the input shape as: void f(int a[], int N) { int i; for (i = 0; i < N; ++i) a[i] = i; }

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
- The file has 43 lines and defines 1 function(s): `f`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `MustWriteAccess`, `Reduction Type`, `Context`, `Assumed Context`, `Arrays`.
