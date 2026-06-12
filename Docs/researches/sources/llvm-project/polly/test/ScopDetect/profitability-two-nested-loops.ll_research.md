# Research: sources/llvm-project/polly/test/ScopDetect/profitability-two-nested-loops.ll

## Purpose
This LLVM IR file is a focused Polly regression test for profitability heuristics for nested loops. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: next => bb3

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %A, i64 %p)`.
- Important IR operations/data carriers: `phi` (3), `getelementptr` (1), `load` (1), `store` (1), `icmp` (4), `fence` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb3`, `bb4`, `bb5`, `next`, `bb6`, `bb7`, `bb8`, `bb9`, `bb10`, `bb11`, `bb12`, `bb18`, `bb20`, ... (19 total).
- Branch structure includes unconditional branch to `bb3`; conditional on `%exitcond2` to `bb5` or `bb4`; unconditional branch to `bb27`; unconditional branch to `next`; conditional on `%tmp` to `bb6` or `bb24`; unconditional branch to `bb7`; plus 12 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- Profitability thresholds are policy-sensitive; changing them may intentionally change this test even without affecting legality.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: next => bb3

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/profitability-two-nested-loops.ll` as requested.
- The file contains 93 line(s), 1 defined function(s), 19 labelled block(s), and 1 FileCheck expectation line(s).
