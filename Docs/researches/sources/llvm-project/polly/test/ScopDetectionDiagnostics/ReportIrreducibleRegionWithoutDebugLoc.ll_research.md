# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportIrreducibleRegionWithoutDebugLoc.ll

## Purpose
This LLVM IR file is a focused Polly regression test for irreducible-region diagnostics without debug locations. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: <unknown>:0:0: Irreducible region encountered in control flow.

## Important APIs/Data Structures
- IR entry point(s): `@hoge(ptr %arg)`.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `bb1`, `bb2`, `bb4`, `bb5`, `bb6`, `bb3`.
- Branch structure includes conditional on `false` to `bb2` or `bb3`; conditional on `false` to `bb4` or `bb5`; conditional on `false` to `bb3` or `bb5`; unconditional branch to `bb6`; unconditional branch to `bb4`.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -pass-remarks-missed=polly-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Pass remark emission and failure tracking are part of the dependency surface for this diagnostic test.

## Integration Points
- This file integrates with the Polly `ScopDetectionDiagnostics` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It connects Polly legality failures to user-facing diagnostics, including debug-location mapping when metadata is present.
- An invalid-region or remark check means this file guards rejection reasons as part of Polly user diagnostics.

## Risks
- Diagnostic text, debug locations, and remark wording are part of the expected behavior; small wording or location changes can break this test while the optimizer remains functionally correct.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -pass-remarks-missed=polly-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: remark: <unknown>:0:0: Irreducible region encountered in control flow.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportIrreducibleRegionWithoutDebugLoc.ll` as requested.
- The file contains 24 line(s), 1 defined function(s), 6 labelled block(s), and 1 FileCheck expectation line(s).
