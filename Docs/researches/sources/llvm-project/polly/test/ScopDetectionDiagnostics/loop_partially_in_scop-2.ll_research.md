# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_partially_in_scop-2.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for a second partially-contained-loop case. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region.

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %str0)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `load` (1), `icmp` (1).
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `if.end32`, `while.cond`, `lor.end`, `exit`.
- Branch structure includes unconditional branch to `while.cond`; conditional on `%tmp6` to `while.cond` or `lor.end`; conditional on `false` to `exit` or `while.cond`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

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
- The local FileCheck expectations assert: remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_partially_in_scop-2.ll` as requested.
- The file contains 22 line(s), 1 defined function(s), 4 labelled block(s), and 1 FileCheck expectation line(s).
