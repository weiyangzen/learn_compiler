# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/invariant_loads_dependent_in_non_affine_region.ll

## Purpose
This LLVM IR file is a focused Polly regression test for invariant loads that depend on non-affine-region execution. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Invariant Accesses: { ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_for_body__TO__if_end[i0] -> MemRef_B[0] }; Execution Context: {  :  } } Statements { Stmt_for_body__TO__if_end ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_for_body__TO__if_end[i0] -> MemRef_C[0] }; }

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A, ptr %B, ptr %C)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (2), `load` (3), `store` (1), `icmp` (2).
- Polly output data structures under test include statement domains, schedules, memory accesses, and MemRef relations printed by ScopInfo.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `if.then`, `if.end`, `for.inc`, `for.end`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%exitcond` to `for.body` or `for.end`; conditional on `%cmp1` to `if.then` or `if.end`; unconditional branch to `if.end`; unconditional branch to `for.inc`; unconditional branch to `for.cond`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly -polly-invariant-load-hoisting=true '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Invariant Accesses: { ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_for_body__TO__if_end[i0] -> MemRef_B[0] }; Execution Context: {  :  } } Statements { Stmt_for_body__TO__if_end ReadAccess := [Reduction Type: NONE] [Scalar: 0] { Stmt_for_body__TO__if_end[i0] -> MemRef_C[0] }; }

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/NonAffine/invariant_loads_dependent_in_non_affine_region.ll` as requested.
- The file contains 57 line(s), 1 defined function(s), 7 labelled block(s), and 10 FileCheck expectation line(s).
