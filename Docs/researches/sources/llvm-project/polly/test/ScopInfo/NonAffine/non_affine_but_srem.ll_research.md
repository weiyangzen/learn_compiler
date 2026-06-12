# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_but_srem.ll

## Purpose
This LLVM IR file is a focused Polly regression test for ScopInfo modelling of remainder-derived non-affine accesses. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Statements { Stmt_bb2 Domain := [n] -> { Stmt_bb2[i0] : 0 <= i0 <= 99 }; Schedule := [n] -> { Stmt_bb2[i0] -> [i0] }; ReadAccess :=    [Reduction Type: NONE] [Scalar: 0] [n] -> { Stmt_bb2[i0] -> MemRef_A[o0] : (-n + o0) mod 42 = 0 and -41 <= o0 <= 41 and ((n < 0 and o0 <= 0) or (n >= 0 and o0 >= 0)) } MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0] [n] -> { Stmt_bb2[i0] -> MemRef_A[o0] : (-n + o0) mod 42 = 0 and -41 <= o0 <= 41 and ((n < 0 and o0 <= 0) or (n >= 0 and o0 >= 0)) }

## Important APIs/Data Structures
- IR entry point(s): `@pos(ptr %A, i64 %n)`, `@neg(ptr %A, i64 %n)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (2), `load` (2), `store` (2), `icmp` (2), `srem` (2).
- Polly output data structures under test include statement domains, schedules, memory accesses, and MemRef relations printed by ScopInfo.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb2`, `bb6`, `bb8`, `bb`, `bb1`, `bb2`, `bb6`, `bb8`.
- Branch structure includes unconditional branch to `bb1`; conditional on `%exitcond` to `bb2` or `bb8`; unconditional branch to `bb6`; unconditional branch to `bb1`; unconditional branch to `bb1`; conditional on `%exitcond` to `bb2` or `bb8`; plus 2 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Statements { Stmt_bb2 Domain := [n] -> { Stmt_bb2[i0] : 0 <= i0 <= 99 }; Schedule := [n] -> { Stmt_bb2[i0] -> [i0] }; ReadAccess :=    [Reduction Type: NONE] [Scalar: 0] [n] -> { Stmt_bb2[i0] -> MemRef_A[o0] : (-n + o0) mod 42 = 0 and -41 <= o0 <= 41 and ((n < 0 and o0 <= 0) or (n >= 0 and o0 >= 0)) } MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0] [n] -> { Stmt_bb2[i0] -> MemRef_A[o0] : (-n + o0) mod 42 = 0 and -41 <= o0 <= 41 and ((n < 0 and o0 <= 0) or (n >= 0 and o0 >= 0)) }

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_but_srem.ll` as requested.
- The file contains 88 line(s), 2 defined function(s), 10 labelled block(s), and 22 FileCheck expectation line(s).
