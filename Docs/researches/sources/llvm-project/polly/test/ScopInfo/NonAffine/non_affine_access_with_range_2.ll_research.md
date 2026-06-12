# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_access_with_range_2.ll

## Purpose
This LLVM IR file is a focused Polly regression test for non-affine access modelling with a known value range. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Statements { Stmt_bb7 Domain := { Stmt_bb7[i0, i1] : 0 <= i0 <= 127 and 0 <= i1 <= 15 }; Schedule := { Stmt_bb7[i0, i1] -> [i0, i1] }; ReadAccess :=    [Reduction Type: +] [Scalar: 0] { Stmt_bb7[i0, i1] -> MemRef_A[o0] : 0 <= o0 <= 2048 }; MayWriteAccess :=    [Reduction Type: +] [Scalar: 0] { Stmt_bb7[i0, i1] -> MemRef_A[o0] : 0 <= o0 <= 2048 };

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (1), `load` (1), `store` (1), `icmp` (2).
- Polly output data structures under test include statement domains, schedules, memory accesses, and MemRef relations printed by ScopInfo.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb4`, `bb5`, `bb6`, `bb7`, `bb11`, `bb12`, `bb13`, `bb14`.
- Branch structure includes unconditional branch to `bb4`; conditional on `%exitcond3` to `bb5` or `bb14`; unconditional branch to `bb6`; conditional on `%exitcond` to `bb7` or `bb12`; unconditional branch to `bb11`; unconditional branch to `bb6`; plus 2 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.

## Risks
- ScalarEvolution and non-affine modelling changes can alter whether the access is represented as a parameterized relation, boxed statement, or invalid region.
- Delinearization and array-shape inference are fragile around pointer arithmetic, undefined sizes, and multiple accesses that suggest incompatible dimensions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Statements { Stmt_bb7 Domain := { Stmt_bb7[i0, i1] : 0 <= i0 <= 127 and 0 <= i1 <= 15 }; Schedule := { Stmt_bb7[i0, i1] -> [i0, i1] }; ReadAccess :=    [Reduction Type: +] [Scalar: 0] { Stmt_bb7[i0, i1] -> MemRef_A[o0] : 0 <= o0 <= 2048 }; MayWriteAccess :=    [Reduction Type: +] [Scalar: 0] { Stmt_bb7[i0, i1] -> MemRef_A[o0] : 0 <= o0 <= 2048 };

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_access_with_range_2.ll` as requested.
- The file contains 61 line(s), 1 defined function(s), 9 labelled block(s), and 11 FileCheck expectation line(s).
