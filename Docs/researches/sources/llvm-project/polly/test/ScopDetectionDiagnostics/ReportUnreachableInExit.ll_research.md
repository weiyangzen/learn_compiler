# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportUnreachableInExit.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for unreachable instructions in an exit path. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Unreachable in exit block

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A, i64 %N)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `store` (1), `icmp` (1), `fence` (2), `unreachable` (1).

## Control Flow
- Basic blocks visible in the file: `entry`, `for.i`, `return`.
- Branch structure includes unconditional branch to `for.i`; conditional on `%exitcond` to `return` or `for.i`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output -pass-remarks-missed=polly-detect < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Pass remark emission and failure tracking are part of the dependency surface for this diagnostic test.

## Integration Points
- This file integrates with the Polly `ScopDetectionDiagnostics` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It connects Polly legality failures to user-facing diagnostics, including debug-location mapping when metadata is present.

## Risks
- Diagnostic text, debug locations, and remark wording are part of the expected behavior; small wording or location changes can break this test while the optimizer remains functionally correct.
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output -pass-remarks-missed=polly-detect < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Unreachable in exit block

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportUnreachableInExit.ll` as requested.
- The file contains 30 line(s), 1 defined function(s), 3 labelled block(s), and 1 FileCheck expectation line(s).
