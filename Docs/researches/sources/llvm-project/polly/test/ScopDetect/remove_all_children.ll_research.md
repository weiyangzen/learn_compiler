# Research: sources/llvm-project/polly/test/ScopDetect/remove_all_children.ll

## Purpose
This LLVM IR file is a focused Polly regression test for removal of child regions after parent-region rejection. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region Valid Region for Scop: if.end33 => while.cond.loopexit Valid Region

## Important APIs/Data Structures
- IR entry point(s): `@remove_all_children(ptr %eclass)`.
- Important IR operations/data carriers: `phi` (2), `store` (1), `fence` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `while.cond.loopexit`, `while.body`, `while.cond.backedge`, `if.end33`, `while.body36`, `while.end44`, `while.body50`, `while.end60`.
- Branch structure includes unconditional branch to `while.body`; unconditional branch to `while.cond.backedge`; unconditional branch to `if.end33`; conditional on `false` to `while.body` or `while.end60`; conditional on `false` to `while.body36` or `while.end44`; conditional on `false` to `while.body36` or `while.end44`; plus 2 more branch edge(s).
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
- The local FileCheck expectations assert: Valid Region Valid Region for Scop: if.end33 => while.cond.loopexit Valid Region

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/remove_all_children.ll` as requested.
- The file contains 42 line(s), 1 defined function(s), 9 labelled block(s), and 3 FileCheck expectation line(s).
