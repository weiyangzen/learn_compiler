# Research: sources/llvm-project/polly/test/ScopInfo/20111108-Parameter-not-detected.ll

## Purpose
This LLVM IR file is a focused Polly regression test for historical ScopInfo coverage for missing parameter detection. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: p0: {0,+,1}<nuw><nsw><%for.cond> Statements { Stmt_if_then Domain := [p_0] -> { Stmt_if_then[i0] : i0 >= 0 and 999 - p_0 <= i0 <= 1022 }; Schedule := [p_0] -> { Stmt_if_then[i0] -> [0, i0] }; MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0] [p_0] -> { Stmt_if_then[i0] -> MemRef_A[i0] }; Stmt_for_inc5

## Important APIs/Data Structures
- IR entry point(s): `@main(ptr %A)`.
- External or intrinsic declarations: `@foo()`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (1), `store` (1), `call` (1), `icmp` (3).
- Polly output data structures under test include statement domains, schedules, memory accesses, and MemRef relations printed by ScopInfo.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `if.then`, `if.end`, `for.inc`, `for.end`, `for.inc5`, `for.end7`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%exitcond5` to `for.body` or `for.end7`; unconditional branch to `for.cond1`; conditional on `%exitcond` to `for.body3` or `for.end`; conditional on `%cmp4` to `if.then` or `if.end`; unconditional branch to `if.end`; plus 4 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.

## Risks
- Delinearization and array-shape inference are fragile around pointer arithmetic, undefined sizes, and multiple accesses that suggest incompatible dimensions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: p0: {0,+,1}<nuw><nsw><%for.cond> Statements { Stmt_if_then Domain := [p_0] -> { Stmt_if_then[i0] : i0 >= 0 and 999 - p_0 <= i0 <= 1022 }; Schedule := [p_0] -> { Stmt_if_then[i0] -> [0, i0] }; MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0] [p_0] -> { Stmt_if_then[i0] -> MemRef_A[i0] }; Stmt_for_inc5

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/20111108-Parameter-not-detected.ll` as requested.
- The file contains 71 line(s), 1 defined function(s), 11 labelled block(s), and 17 FileCheck expectation line(s).
