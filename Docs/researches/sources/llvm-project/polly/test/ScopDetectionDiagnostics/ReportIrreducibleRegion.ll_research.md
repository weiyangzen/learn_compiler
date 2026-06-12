# Research: sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportIrreducibleRegion.ll

## Purpose
This LLVM IR file is a focused Polly regression test for irreducible-region diagnostics with debug locations. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: remark: ReportIrreducibleRegion.c:3:7: The following errors keep this region from being a Scop. remark: ReportIrreducibleRegion.c:9:4: Irreducible region encountered in control flow. remark: ReportIrreducibleRegion.c:9:4: Invalid Scop candidate ends here.

## Important APIs/Data Structures
- IR entry point(s): `@foo(i32 %a, i32 %b)`.
- External or intrinsic declarations: `@llvm.dbg.declare(metadata, metadata, metadata)`.
- Important IR operations/data carriers: `load` (5), `store` (4), `call` (2), `icmp` (3).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.
- The key negative data structure is Polly detection-failure state, surfaced through invalid-region messages or pass remarks.

## Control Flow
- Basic blocks visible in the file: `entry`, `if.then`, `if.then2`, `LABEL1`, `if.end`, `if.then4`, `if.end5`, `if.end6`.
- Branch structure includes conditional on `%cmp` to `if.then` or `if.end6`; conditional on `%cmp1` to `if.then2` or `if.end`; unconditional branch to `LABEL1`; unconditional branch to `if.end`; conditional on `%cmp3` to `if.then4` or `if.end5`; unconditional branch to `LABEL1`; plus 1 more branch edge(s).

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -pass-remarks-missed=polly-detect -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -pass-remarks-missed=polly-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: remark: ReportIrreducibleRegion.c:3:7: The following errors keep this region from being a Scop. remark: ReportIrreducibleRegion.c:9:4: Irreducible region encountered in control flow. remark: ReportIrreducibleRegion.c:9:4: Invalid Scop candidate ends here.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetectionDiagnostics/ReportIrreducibleRegion.ll` as requested.
- The file contains 113 line(s), 1 defined function(s), 8 labelled block(s), and 3 FileCheck expectation line(s).
