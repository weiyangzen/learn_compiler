# Research: sources/llvm-project/polly/test/ScopDetect/more-than-one-loop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for region detection when more than one loop is present. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop:

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %A, ptr %B, i64 %N)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (2), `load` (2), `store` (2), `icmp` (3).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `bb`, `bb2`, `bb3`, `bb4`, `bb9`, `bb11`, `bb12`, `bb13`, `bb14`, `bb19`, `bb21`, `bb22`.
- Branch structure includes unconditional branch to `bb`; conditional on `%tmp` to `bb2` or `bb12`; unconditional branch to `bb3`; conditional on `%exitcond` to `bb4` or `bb11`; unconditional branch to `bb9`; unconditional branch to `bb3`; plus 6 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`; `opt %loadNPMPolly -polly-process-unprofitable=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop:

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/more-than-one-loop.ll` as requested.
- The file contains 73 line(s), 1 defined function(s), 13 labelled block(s), and 1 FileCheck expectation line(s).
