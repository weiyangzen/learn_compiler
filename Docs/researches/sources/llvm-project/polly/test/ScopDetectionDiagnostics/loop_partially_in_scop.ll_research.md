# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_partially_in_scop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for loops only partly covered by a candidate SCoP. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region. remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region.

## Important APIs/Data Structures
- IR entry point(s): `@baz(i32 %before)`.
- Important IR operations/data carriers: `phi` (1), `icmp` (1), `udiv` (1), `unreachable` (1).
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb2`, `bb7`, `bb8`, `bb9`.
- Branch structure includes unconditional branch to `bb1`; unconditional branch to `bb2`; conditional on `%tmp6` to `bb7` or `bb2`; conditional on `undef` to `bb8` or `bb2`; conditional on `undef` to `bb9` or `bb2`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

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
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -pass-remarks-missed=polly-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region. remark: <unknown>:0:0: Loop cannot be handled because not all latches are part of loop region.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_partially_in_scop.ll` as requested.
- The file contains 32 line(s), 1 defined function(s), 6 labelled block(s), and 2 FileCheck expectation line(s).
