# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_conditional_nested.ll

## Purpose
This LLVM IR file is a focused Polly regression test for nested non-affine conditionals in ScopInfo. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Region: %bb1---%bb18 Max Loop Depth:  1 Statements { Stmt_bb2__TO__bb16 Schedule := { Stmt_bb2__TO__bb16[i0] -> [i0] }; ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_bb2__TO__bb16[i0] -> MemRef_A[i0] }; ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_bb2__TO__bb16[i0] -> MemRef_A[-1 + i0] };

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (4), `load` (3), `store` (1), `icmp` (3).
- Polly output data structures under test include statement domains, schedules, memory accesses, and MemRef relations printed by ScopInfo.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb2`, `bb5`, `bb10`, `bb15`, `bb16`, `bb17`, `bb18`.
- Branch structure includes unconditional branch to `bb1`; conditional on `%exitcond` to `bb2` or `bb18`; conditional on `%tmp4` to `bb16` or `bb5`; conditional on `%tmp9` to `bb15` or `bb10`; unconditional branch to `bb15`; unconditional branch to `bb16`; plus 2 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-allow-nonaffine-branches '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Region: %bb1---%bb18 Max Loop Depth:  1 Statements { Stmt_bb2__TO__bb16 Schedule := { Stmt_bb2__TO__bb16[i0] -> [i0] }; ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_bb2__TO__bb16[i0] -> MemRef_A[i0] }; ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_bb2__TO__bb16[i0] -> MemRef_A[-1 + i0] };

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_conditional_nested.ll` as requested.
- The file contains 70 line(s), 1 defined function(s), 9 labelled block(s), and 15 FileCheck expectation line(s).
