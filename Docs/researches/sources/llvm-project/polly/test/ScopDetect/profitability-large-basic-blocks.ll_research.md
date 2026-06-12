# Research: sources/llvm-project/polly/test/ScopDetect/profitability-large-basic-blocks.ll

## Purpose
This LLVM IR file is a focused Polly regression test for profitability heuristics for large straight-line blocks. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %A, ptr %B, i64 %N)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `load` (1), `store` (1), `icmp` (1).

## Control Flow
- Basic blocks visible in the file: `entry`, `header`, `exit`.
- Branch structure includes unconditional branch to `header`; conditional on `%exitcond` to `header` or `exit`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-process-unprofitable=false -polly-detect-profitability-min-per-loop-insts=40 '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PROFITABLE`; `opt %loadNPMPolly -polly-process-unprofitable=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PROFITABLE`; `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=UNPROFITABLE`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- Profitability thresholds are policy-sensitive; changing them may intentionally change this test even without affecting legality.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=false -polly-detect-profitability-min-per-loop-insts=40 '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PROFITABLE`
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PROFITABLE`
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=UNPROFITABLE`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/profitability-large-basic-blocks.ll` as requested.
- The file contains 78 line(s), 1 defined function(s), 3 labelled block(s), and 0 FileCheck expectation line(s).
