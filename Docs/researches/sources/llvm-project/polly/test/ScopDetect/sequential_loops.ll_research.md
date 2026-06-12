# Research: sources/llvm-project/polly/test/ScopDetect/sequential_loops.ll

## Purpose
This LLVM IR file is a focused Polly regression test for sequential-loop region selection. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Detected Scops in Function f1 Detected Scops in Function f2 Valid Region for Scop: for.i.1 => return

## Important APIs/Data Structures
- IR entry point(s): `@f1(ptr %A, i64 %N)`, `@f2(ptr %A, i64 %N)`.
- Important IR operations/data carriers: `phi` (4), `getelementptr` (4), `store` (4), `icmp` (4), `fence` (4).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.i.1`, `for.i.2`, `return`, `entry`, `for.i.1`, `preheader`, `for.i.2`, `return`.
- Branch structure includes unconditional branch to `for.i.1`; conditional on `%exitcond` to `for.i.2` or `for.i.1`; conditional on `%exitcond.2` to `return` or `for.i.2`; unconditional branch to `for.i.1`; conditional on `%exitcond` to `preheader` or `for.i.1`; unconditional branch to `for.i.2`; plus 1 more branch edge(s).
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
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Detected Scops in Function f1 Detected Scops in Function f2 Valid Region for Scop: for.i.1 => return

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/sequential_loops.ll` as requested.
- The file contains 92 line(s), 2 defined function(s), 9 labelled block(s), and 3 FileCheck expectation line(s).
