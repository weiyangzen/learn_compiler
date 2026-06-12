# Research: sources/llvm-project/polly/test/ScopDetect/scev_remove_max.ll

## Purpose
This LLVM IR file is a focused Polly regression test for ScalarEvolution max-expression simplification in SCoP detection. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@Maze2Mech(i64 %i, i64 %b1, i64 %yStart)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `load` (2), `icmp` (1), `select` (1), `unreachable` (1).

## Control Flow
- Basic blocks visible in the file: `.split`, `DrawSegment.exit34`, `.lr.ph.i24`, `bb`, `DrawSegment.exit`.
- Branch structure includes conditional on `undef` to `DrawSegment.exit` or `DrawSegment.exit34`; unconditional branch to `.lr.ph.i24`; conditional on `false` to `bb` or `.lr.ph.i24`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect < %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect < %s`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/scev_remove_max.ll` as requested.
- The file contains 40 line(s), 1 defined function(s), 5 labelled block(s), and 0 FileCheck expectation line(s).
