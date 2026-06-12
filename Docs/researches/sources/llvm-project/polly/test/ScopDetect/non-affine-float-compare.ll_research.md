# Research: sources/llvm-project/polly/test/ScopDetect/non-affine-float-compare.ll

## Purpose
This LLVM IR file is a focused Polly regression test for non-affine control caused by floating-point comparison. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: bb1 => bb14

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (3), `load` (3), `store` (1), `icmp` (1), `fcmp` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb2`, `bb8`, `bb12`, `bb13`, `bb14`.
- Branch structure includes unconditional branch to `bb1`; conditional on `%exitcond` to `bb2` or `bb14`; conditional on `%tmp7` to `bb8` or `bb12`; unconditional branch to `bb12`; unconditional branch to `bb13`; unconditional branch to `bb1`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-allow-nonaffine-branches '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- ScalarEvolution and non-affine modelling changes can alter whether the access is represented as a parameterized relation, boxed statement, or invalid region.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: bb1 => bb14

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/non-affine-float-compare.ll` as requested.
- The file contains 46 line(s), 1 defined function(s), 7 labelled block(s), and 1 FileCheck expectation line(s).
