# Research: sources/llvm-project/polly/test/ScopDetect/only-one-affine-loop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for selection of a single affine loop from surrounding code. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: for.cond => for.end.51

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (8), `getelementptr` (4), `load` (4), `store` (3), `icmp` (8).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.cond`, `for.body`, `for.cond.1`, `for.body.3`, `for.cond.4`, `for.body.6`, `for.inc`, `for.end`, `for.inc.8`, `for.end.10`, `for.cond.12`, `for.body.15`, `for.cond.17`, ... (31 total).
- Branch structure includes unconditional branch to `for.cond`; conditional on `%exitcond9` to `for.body` or `for.end.51`; unconditional branch to `for.cond.1`; conditional on `%cmp2` to `for.body.3` or `for.end.10`; unconditional branch to `for.cond.4`; conditional on `%exitcond` to `for.body.6` or `for.end`; plus 24 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-process-unprofitable=false -polly-allow-nonaffine-loops '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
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
- RUN pipeline: `opt %loadNPMPolly -polly-process-unprofitable=false -polly-allow-nonaffine-loops '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: for.cond => for.end.51

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/only-one-affine-loop.ll` as requested.
- The file contains 166 line(s), 1 defined function(s), 31 labelled block(s), and 1 FileCheck expectation line(s).
