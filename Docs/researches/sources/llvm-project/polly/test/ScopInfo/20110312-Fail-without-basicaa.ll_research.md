# Research: sources/llvm-project/polly/test/ScopInfo/20110312-Fail-without-basicaa.ll

## Purpose
This LLVM IR file is a focused Polly regression test for historical ScopInfo coverage for operation without BasicAA. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@main()`.
- Important IR operations/data carriers: `phi` (1), `load` (1), `store` (2), `icmp` (1).

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.body`, `for.end`.
- Branch structure includes unconditional branch to `entry.split`; unconditional branch to `for.body`; conditional on `%exitcond` to `for.end` or `for.body`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/20110312-Fail-without-basicaa.ll` as requested.
- The file contains 26 line(s), 1 defined function(s), 4 labelled block(s), and 0 FileCheck expectation line(s).
