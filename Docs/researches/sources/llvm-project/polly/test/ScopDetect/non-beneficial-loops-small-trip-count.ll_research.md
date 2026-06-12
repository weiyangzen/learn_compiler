# Research: sources/llvm-project/polly/test/ScopDetect/non-beneficial-loops-small-trip-count.ll

## Purpose
This LLVM IR file is a focused Polly regression test for profitability rejection for low-trip-count loops. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (4), `getelementptr` (4), `load` (4), `store` (1), `icmp` (4).

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.3`, `for.cond.4`, `for.body.6`, `for.cond.7`, `for.body.9`, `for.inc`, `for.end`, `for.inc.18`, `for.end.20`, `for.inc.21`, ... (17 total).
- Branch structure includes unconditional branch to `for.cond`; conditional on `%exitcond5` to `for.body` or `for.end.26`; unconditional branch to `for.cond.1`; conditional on `%exitcond2` to `for.body.3` or `for.end.23`; unconditional branch to `for.cond.4`; conditional on `%exitcond1` to `for.body.6` or `for.end.20`; plus 10 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- Profitability thresholds are policy-sensitive; changing them may intentionally change this test even without affecting legality.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/non-beneficial-loops-small-trip-count.ll` as requested.
- The file contains 95 line(s), 1 defined function(s), 17 labelled block(s), and 1 FileCheck expectation line(s).
