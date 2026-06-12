# Research: sources/llvm-project/polly/test/ScopDetect/multidim_two_accesses_different_delinearization.ll

## Purpose
This LLVM IR file is a focused Polly regression test for delinearization when two accesses imply different multidimensional shapes. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop

## Important APIs/Data Structures
- IR entry point(s): `@foo(i64 %n, i64 %m, ptr %A)`.
- Important IR operations/data carriers: `phi` (2), `getelementptr` (2), `store` (2), `icmp` (2).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.i`, `for.j`, `for.i.inc`, `end`.
- Branch structure includes unconditional branch to `for.i`; unconditional branch to `for.j`; conditional on `%j.exitcond` to `for.i.inc` or `for.j`; conditional on `%i.exitcond` to `end` or `for.i`.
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
- Delinearization and array-shape inference are fragile around pointer arithmetic, undefined sizes, and multiple accesses that suggest incompatible dimensions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/multidim_two_accesses_different_delinearization.ll` as requested.
- The file contains 44 line(s), 1 defined function(s), 5 labelled block(s), and 1 FileCheck expectation line(s).
