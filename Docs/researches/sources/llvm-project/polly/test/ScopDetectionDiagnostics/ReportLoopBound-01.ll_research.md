# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportLoopBound-01.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for loop bounds that cannot be modelled. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A, i32 %n)`.
- External or intrinsic declarations: `@llvm.dbg.declare(metadata, metadata, metadata)`, `@llvm.dbg.value(metadata, i64, metadata, metadata)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (3), `load` (2), `store` (1), `call` (5), `icmp` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.body.lr.ph`, `for.body`, `for.cond.for.end_crit_edge`, `for.end`.
- Branch structure includes unconditional branch to `entry.split`; conditional on `%cmp3` to `for.body.lr.ph` or `for.end`; unconditional branch to `for.body`; conditional on `%cmp` to `for.body` or `for.cond.for.end_crit_edge`; unconditional branch to `for.end`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=REJECTNONAFFINELOOPS`; `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures -polly-allow-nonaffine-loops=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINELOOPS`; `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-process-unprofitable=false -polly-detect-track-failures -polly-allow-nonaffine-loops=true -polly-allow-nonaffine '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINEALL`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Pass remark emission and failure tracking are part of the dependency surface for this diagnostic test.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopDetectionDiagnostics` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It connects Polly legality failures to user-facing diagnostics, including debug-location mapping when metadata is present.

## Risks
- Diagnostic text, debug locations, and remark wording are part of the expected behavior; small wording or location changes can break this test while the optimizer remains functionally correct.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=REJECTNONAFFINELOOPS`
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures -polly-allow-nonaffine-loops=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINELOOPS`
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-process-unprofitable=false -polly-detect-track-failures -polly-allow-nonaffine-loops=true -polly-allow-nonaffine '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINEALL`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportLoopBound-01.ll` as requested.
- The file contains 102 line(s), 1 defined function(s), 6 labelled block(s), and 0 FileCheck expectation line(s).
