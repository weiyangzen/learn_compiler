# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportLoopHasNoExit.ll

## Purpose
This LLVM IR file is a focused Polly regression test for diagnostics for loops without an exit block. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: ReportLoopHasNoExit.c:7:7: Loop cannot be handled because it has no exit.

## Important APIs/Data Structures
- IR entry point(s): `@func(i32 %param0, i32 %N, ptr %A)`.
- External or intrinsic declarations: `@llvm.dbg.declare(metadata, metadata, metadata)`.
- Important IR operations/data carriers: `getelementptr` (2), `load` (8), `store` (7), `icmp` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `if.then`, `while.body`, `if.else`, `if.end`, `for.inc`, `for.end`.
- Branch structure includes unconditional branch to `for.cond`; conditional on `%cmp` to `for.body` or `for.end`; conditional on `%tobool` to `if.then` or `if.else`; unconditional branch to `while.body`; unconditional branch to `while.body`; unconditional branch to `if.end`; plus 2 more branch edge(s).

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-allow-nonaffine-loops '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`; `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-allow-nonaffine-loops '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- RUN pipeline: `opt %loadNPMPolly -pass-remarks-missed=polly-detect -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: remark: ReportLoopHasNoExit.c:7:7: Loop cannot be handled because it has no exit.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportLoopHasNoExit.ll` as requested.
- The file contains 102 line(s), 1 defined function(s), 9 labelled block(s), and 1 FileCheck expectation line(s).
