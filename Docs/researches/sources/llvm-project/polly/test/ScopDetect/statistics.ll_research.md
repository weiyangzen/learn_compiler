# Research: sources/llvm-project/polly/test/ScopDetect/statistics.ll

## Purpose
This LLVM IR file is a focused Polly regression test for Polly SCoP-detection statistics output. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: 4 polly-detect     - Maximal number of loops in scops (profitable scops only) 4 polly-detect     - Maximal number of loops in scops 11 polly-detect     - Number of loops in scops (profitable scops only) 11 polly-detect     - Number of loops in scops 11 polly-detect     - Number of total loops 6 polly-detect     - Number of scops (profitable scops only) 1 polly-detect     - Number of scops with maximal loop depth 4 (profitable scops only) 2 polly-detect     - Number of scops with maximal loop ...

## Important APIs/Data Structures
- IR entry point(s): `@foo_0d(ptr %A)`, `@foo_1d(ptr %A)`, `@foo_2d(ptr %A)`, `@foo_3d(ptr %A)`, `@foo_4d(ptr %A)`, `@foo_zero_iterations(ptr %A)`.
- Important IR operations/data carriers: `phi` (11), `getelementptr` (5), `load` (5), `store` (6), `icmp` (11).

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `block`, `exit`, `bb`, `bb1`, `bb2`, `bb6`, `bb8`, `bb`, `bb2`, `bb3`, `bb4`, `bb5`, ... (53 total).
- Branch structure includes unconditional branch to `bb1`; conditional on `true` to `exit` or `block`; unconditional branch to `exit`; unconditional branch to `bb1`; conditional on `%exitcond` to `bb2` or `bb8`; unconditional branch to `bb6`; plus 41 more branch edge(s).
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -stats -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -stats -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: 4 polly-detect     - Maximal number of loops in scops (profitable scops only) 4 polly-detect     - Maximal number of loops in scops 11 polly-detect     - Number of loops in scops (profitable scops only) 11 polly-detect     - Number of loops in scops 11 polly-detect     - Number of total loops 6 polly-detect     - Number of scops (profitable scops only) 1 polly-detect     - Number of scops with maximal loop depth 4 (profitable scops only) 2 polly-detect     - Number of scops with maximal loop ...

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/statistics.ll` as requested.
- The file contains 300 line(s), 6 defined function(s), 53 labelled block(s), and 17 FileCheck expectation line(s).
