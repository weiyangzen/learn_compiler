# Research: sources/llvm-project/polly/test/ScopDetect/multidim.ll

## Purpose
This LLVM IR file is a focused Polly regression test for multidimensional array delinearization in Polly. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: bb19 => bb20

## Important APIs/Data Structures
- IR entry point(s): `@hoge(ptr %arg)`.
- Important IR operations/data carriers: `getelementptr` (4), `load` (1), `unreachable` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `bb`, `bb9`, `bb19`, `bb20`, `bb24`.
- Branch structure includes unconditional branch to `bb9`; unconditional branch to `bb19`; conditional on `false` to `bb19` or `bb20`; unconditional branch to `bb24`.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- Delinearization and array-shape inference are fragile around pointer arithmetic, undefined sizes, and multiple accesses that suggest incompatible dimensions.
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: bb19 => bb20

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/multidim.ll` as requested.
- The file contains 35 line(s), 1 defined function(s), 5 labelled block(s), and 1 FileCheck expectation line(s).
