# Research: sources/llvm-project/polly/test/ScopDetect/keep_going_expansion.ll

## Purpose
This LLVM IR file is a focused Polly regression test for failure recovery when Polly continues expanding or evaluating candidates after a rejection. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: for.body => for.body4

## Important APIs/Data Structures
- IR entry point(s): `@a(i32 %n, ptr noalias %A, ptr noalias %B)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (4), `load` (2), `store` (2), `icmp` (2).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.cond2.preheader`, `for.body`, `for.body4`, `for.end9`.
- Branch structure includes unconditional branch to `entry.split`; unconditional branch to `for.body`; unconditional branch to `for.body4`; conditional on `%exitcond3` to `for.body` or `for.cond2.preheader`; conditional on `%exitcond` to `for.body4` or `for.end9`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-detect-track-failures -polly-detect-keep-going '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Pass remark emission and failure tracking are part of the dependency surface for this diagnostic test.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-detect-track-failures -polly-detect-keep-going '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: for.body => for.body4

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/keep_going_expansion.ll` as requested.
- The file contains 45 line(s), 1 defined function(s), 6 labelled block(s), and 1 FileCheck expectation line(s).
