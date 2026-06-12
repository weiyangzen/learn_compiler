# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_has_multiple_exits.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for loops with multiple exits. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: uuencode.c:76:13: The following errors keep this region from being a Scop. remark: uuencode.c:83:3: Loop cannot be handled because it has multiple exits. remark: uuencode.c:95:21: Invalid Scop candidate ends here.

## Important APIs/Data Structures
- IR entry point(s): `@encode_line(ptr nocapture readonly %input, i32 %offset, i32 %octets, ptr nocapture %line)`.
- External or intrinsic declarations: `@llvm.dbg.value(metadata, metadata, metadata)`.
- Important IR operations/data carriers: `phi` (4), `getelementptr` (20), `load` (12), `store` (15), `call` (50), `icmp` (3).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.body.preheader`, `for.body`, `if.else`, `if.then54`, `if.then84`, `if.end126`, `for.end`.
- Branch structure includes unconditional branch to `entry.split`; conditional on `%cmp220` to `for.body.preheader` or `for.end`; unconditional branch to `for.body`; conditional on `%cmp3` to `if.end126` or `if.else`; unconditional branch to `for.end`; unconditional branch to `for.end`; plus 2 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output 2>&1 < %s | FileCheck %s -match-full-lines`.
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
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output 2>&1 < %s | FileCheck %s -match-full-lines`
- The local FileCheck expectations assert: remark: uuencode.c:76:13: The following errors keep this region from being a Scop. remark: uuencode.c:83:3: Loop cannot be handled because it has multiple exits. remark: uuencode.c:95:21: Invalid Scop candidate ends here.
- Function attributes are present and may affect pass legality or skip behavior: `attributes #0 = { nounwind readnone speculatable }`.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/loop_has_multiple_exits.ll` as requested.
- The file contains 386 line(s), 1 defined function(s), 9 labelled block(s), and 3 FileCheck expectation line(s).
