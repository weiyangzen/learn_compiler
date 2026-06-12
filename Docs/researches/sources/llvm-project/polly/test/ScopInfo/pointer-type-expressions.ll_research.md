# Research: sources/llvm-project/polly/test/ScopInfo/pointer-type-expressions.ll

## Purpose

Exercises pointer-typed expressions as SCoP parameters when an integer array loop is guarded by a loaded float pointer value. The IR defines `f`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This pointer modeling test observes `Domain`, `Schedule`, `MustWriteAccess`, `Reduction Type`, `Context`, `Assumed Context`, `Invalid Context`.
- The relevant IR data structures are `PHI nodes`, `pointer arithmetic through getelementptr`, `stores`, `integer comparisons`.
- expected statements include `Stmt_store`; memory references include `MemRef_a`; reduction classifications include `NONE`.

## Control Flow

The control flow advances or compares pointer values and then accesses memory through those pointers; ScopInfo must translate the pointer relations into parameterized constraints. The source comments describe the input shape as: void f(int a[], int N, float *P) { int i; for (i = 0; i < N; ++i) if (*P != 0) a[i] = i;

## Dependencies

- LLVM `opt` with the new pass manager Polly plugin loaded via `%loadNPMPolly`.
- Polly ScopInfo, SCoP detection, ScalarEvolution, LoopInfo, and region analysis.
- FileCheck matching of the printed textual model.

## Integration Points

The file integrates with the Polly lit suite under `polly/test/ScopInfo` and protects the textual contract consumed by developers reviewing SCoP changes. It links LLVM pointer arithmetic and comparison semantics to affine parameter and access modeling.

## Risks

- Small printer changes can break FileCheck even when semantics are unchanged.
- ScalarEvolution or LLVM IR canonicalization changes may alter names, domains, or access simplification.
- Pointer wraparound, element-size divisibility, and address-space assumptions can make apparently simple affine bounds invalid.

## Test/Build Signals

- Primary signal is the lit `RUN` line succeeding with FileCheck over `opt` output.
- The file has 46 lines and defines 1 function(s): `f`.
- Expected output mentions `Domain`, `Schedule`, `MustWriteAccess`, `Reduction Type`, `Context`, `Assumed Context`, `Invalid Context`.
