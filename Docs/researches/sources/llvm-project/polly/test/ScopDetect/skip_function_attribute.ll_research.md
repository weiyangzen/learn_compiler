# Research: sources/llvm-project/polly/test/ScopDetect/skip_function_attribute.ll

## Purpose
This LLVM IR file is a focused Polly regression test for function-level opt-out through skip attributes. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop

## Important APIs/Data Structures
- IR entry point(s): `@polly_skip_me(ptr %A, i32 %N)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (2), `load` (1), `store` (1), `icmp` (2).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `entry.split`, `for.body.preheader`, `for.body`, `for.end.loopexit`, `for.end`.
- Branch structure includes unconditional branch to `entry.split`; conditional on `%cmp1` to `for.body.preheader` or `for.end`; unconditional branch to `for.body`; conditional on `%cmp` to `for.body` or `for.end.loopexit`; unconditional branch to `for.end`.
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
- The local FileCheck expectations assert: Valid Region for Scop
- Function attributes are present and may affect pass legality or skip behavior: `attributes #0 = { "polly.skip.fn" }`.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/skip_function_attribute.ll` as requested.
- The file contains 44 line(s), 1 defined function(s), 6 labelled block(s), and 1 FileCheck expectation line(s).
