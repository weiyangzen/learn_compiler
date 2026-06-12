# Research: sources/llvm-project/polly/test/ScopDetect/report-scop-location.ll

## Purpose
This LLVM IR file is a focused Polly regression test for source-location reporting for valid SCoP candidates. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: note: Polly detected an optimizable loop region (scop) in function 'foo' test.c:2: Start of scop test.c:3: End of scop note: Polly detected an optimizable loop region (scop) in function 'bar' test.c:9: Start of scop test.c:13: End of scop

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %A)`, `@bar(ptr %A)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (2), `store` (2), `icmp` (2).
- Debug metadata is present and is significant when diagnostics are checked against source lines or columns.

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.body`, `for.end`, `entry`, `entry.split`, `for.body`, `for.end`.
- Branch structure includes unconditional branch to `entry.split`; unconditional branch to `for.body`; conditional on `%exitcond` to `for.body` or `for.end`; unconditional branch to `entry.split`; unconditional branch to `for.body`; conditional on `%exitcond` to `for.body` or `for.end`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -polly-report -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -polly-report -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: note: Polly detected an optimizable loop region (scop) in function 'foo' test.c:2: Start of scop test.c:3: End of scop note: Polly detected an optimizable loop region (scop) in function 'bar' test.c:9: Start of scop test.c:13: End of scop

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/report-scop-location.ll` as requested.
- The file contains 77 line(s), 2 defined function(s), 8 labelled block(s), and 6 FileCheck expectation line(s).
