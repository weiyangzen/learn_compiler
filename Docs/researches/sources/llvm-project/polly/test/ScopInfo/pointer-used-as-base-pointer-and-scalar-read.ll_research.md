# Research: sources/llvm-project/polly/test/ScopInfo/pointer-used-as-base-pointer-and-scalar-read.ll

## Purpose

Verifies that a pointer can be modeled both as an array base and as a scalar PHI value without merging their ScopArrayInfo roles. The IR defines `foo`.

## Important APIs/Data Structures

- Lit drives Polly with `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The important Polly surfaces are ScopInfo printing, isl-style domains/schedules/access relations, and FileCheck prefixes `CHECK`, `CHECK-NEXT`, `RUN`.
- This pointer modeling test observes `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`, `Arrays`, `Alias Groups`.
- The relevant IR data structures are `PHI nodes`, `stores`, `integer comparisons`.
- expected statements include `Stmt_bb8`, `Stmt_else`, `Stmt_then`; memory references include `MemRef_A`, `MemRef_C`, `MemRef_x__phi`; reduction classifications include `NONE`.

## Control Flow

The control flow advances or compares pointer values and then accesses memory through those pointers; ScopInfo must translate the pointer relations into parameterized constraints. The source comments describe the input shape as: In this test case we pass a pointer %A into a PHI node and also use this pointer as base pointer of an array store. As a result, we get both scalar and array memory accesses to A[] and A[0].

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
- The file has 80 lines and defines 1 function(s): `foo`.
- Expected output mentions `Statements`, `Domain`, `Schedule`, `ReadAccess`, `MustWriteAccess`, `Reduction Type`, `Arrays`, `Alias Groups`.
