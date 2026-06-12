# Research: sources/llvm-project/polly/test/ScopInfo/2015-10-04-Crash-in-domain-generation.ll

## Purpose
This LLVM IR file is a focused Polly regression test for regression coverage for domain-generation crashes. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@kernel_reg_detect(ptr %path)`.
- Important IR operations/data carriers: `phi` (2), `load` (1), `store` (1), `icmp` (2).

## Control Flow
- Basic blocks visible in the file: `entry`, `for.body.6`, `for.inc.40`, `for.inc.43`, `for.end.45`.
- Branch structure includes unconditional branch to `for.body.6`; conditional on `%exitcond` to `for.body.6` or `for.inc.40`; conditional on `%exitcond22` to `for.inc.40` or `for.inc.43`; unconditional branch to `for.end.45`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-allow-nonaffine-loops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-loops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/2015-10-04-Crash-in-domain-generation.ll` as requested.
- The file contains 30 line(s), 1 defined function(s), 5 labelled block(s), and 0 FileCheck expectation line(s).
