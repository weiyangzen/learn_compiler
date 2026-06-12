# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportUnprofitable.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for regions rejected as unprofitable. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: /tmp/test.c:2:3: The following errors keep this region from being a Scop. remark: /tmp/test.c:2:3: No profitable polyhedral optimization found remark: /tmp/test.c:3:10: Invalid Scop candidate ends here. remark: /tmp/test.c:7:3: The following errors keep this region from being a Scop. remark: /tmp/test.c:7:3: No profitable polyhedral optimization found remark: /tmp/test.c:8:10: Invalid Scop candidate ends here.

## Important APIs/Data Structures
- IR entry point(s): `@onlyWrite(ptr %A)`, `@onlyRead(ptr %A)`.
- External or intrinsic declarations: `@llvm.dbg.declare(metadata, metadata, metadata)`, `@llvm.dbg.value(metadata, i64, metadata, metadata)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (2), `load` (1), `store` (1), `call` (6), `icmp` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`, `entry`, `for.cond`, `for.body`, `for.inc`, `for.end`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%exitcond` to `for.body` or `for.end`; unconditional branch to `for.inc`; unconditional branch to `for.cond`; unconditional branch to `for.cond`; conditional on `%exitcond` to `for.body` or `for.end`; plus 2 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output -polly-process-unprofitable=false < %s 2>&1 | FileCheck %s`; `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output -polly-process-unprofitable=false -pass-remarks-output=%t.yaml < %s 2>&1`; `cat %t.yaml | FileCheck -check-prefix=YAML %s`.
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
- Profitability thresholds are policy-sensitive; changing them may intentionally change this test even without affecting legality.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output -polly-process-unprofitable=false < %s 2>&1 | FileCheck %s`
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-detect-track-failures '-passes=polly-custom<detect>' -polly-print-detect -disable-output -polly-process-unprofitable=false -pass-remarks-output=%t.yaml < %s 2>&1`
- RUN pipeline: `cat %t.yaml | FileCheck -check-prefix=YAML %s`
- The local FileCheck expectations assert: remark: /tmp/test.c:2:3: The following errors keep this region from being a Scop. remark: /tmp/test.c:2:3: No profitable polyhedral optimization found remark: /tmp/test.c:3:10: Invalid Scop candidate ends here. remark: /tmp/test.c:7:3: The following errors keep this region from being a Scop. remark: /tmp/test.c:7:3: No profitable polyhedral optimization found remark: /tmp/test.c:8:10: Invalid Scop candidate ends here.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportUnprofitable.ll` as requested.
- The file contains 175 line(s), 2 defined function(s), 10 labelled block(s), and 6 FileCheck expectation line(s).
