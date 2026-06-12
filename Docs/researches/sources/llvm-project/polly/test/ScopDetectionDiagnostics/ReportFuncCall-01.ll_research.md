# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportFuncCall-01.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for unsupported function calls in a candidate. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: ReportFuncCall.c:4:8: The following errors keep this region from being a Scop. remark: ReportFuncCall.c:5:12: This function call cannot be handled. Try to inline it.

## Important APIs/Data Structures
- IR entry point(s): `@a(ptr %A, i32 %n)`.
- External or intrinsic declarations: `@invalidCall(ptr)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `store` (1), `call` (2), `icmp` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.body.lr.ph`, `for.body`, `for.end.loopexit`, `for.end`.
- Branch structure includes conditional on `%cmp1` to `for.body.lr.ph` or `for.end`; unconditional branch to `for.body`; conditional on `%exitcond` to `for.end.loopexit` or `for.body`; unconditional branch to `for.end`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Pass remark emission and failure tracking are part of the dependency surface for this diagnostic test.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopDetectionDiagnostics` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It connects Polly legality failures to user-facing diagnostics, including debug-location mapping when metadata is present.
- An invalid-region or remark check means this file guards rejection reasons as part of Polly user diagnostics.

## Risks
- Diagnostic text, debug locations, and remark wording are part of the expected behavior; small wording or location changes can break this test while the optimizer remains functionally correct.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: remark: ReportFuncCall.c:4:8: The following errors keep this region from being a Scop. remark: ReportFuncCall.c:5:12: This function call cannot be handled. Try to inline it.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportFuncCall-01.ll` as requested.
- The file contains 65 line(s), 1 defined function(s), 5 labelled block(s), and 2 FileCheck expectation line(s).
