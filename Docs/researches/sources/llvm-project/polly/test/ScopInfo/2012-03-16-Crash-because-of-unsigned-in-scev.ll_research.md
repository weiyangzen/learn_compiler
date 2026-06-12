# Research: sources/llvm-project/polly/test/ScopInfo/2012-03-16-Crash-because-of-unsigned-in-scev.ll

## Purpose
This LLVM IR file is a focused Polly regression test for regression coverage for unsigned ScalarEvolution handling. It drives Polly ScopInfo construction and `-polly-print-scops` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: p0: (10 umax %loaded)

## Important APIs/Data Structures
- IR entry point(s): `@foo(ptr %A)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `load` (1), `store` (1), `icmp` (2), `select` (1).

## Control Flow
- Basic blocks visible in the file: `entry`, `if.then132`, `do.body`, `for.end`.
- Branch structure includes unconditional branch to `if.then132`; unconditional branch to `do.body`; conditional on `%exitcond` to `for.end` or `do.body`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopInfo` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It validates the ScopInfo model after detection, including domains, schedules, alias groups, bound checks, or non-affine access relations as printed by Polly.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: p0: (10 umax %loaded)

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopInfo/2012-03-16-Crash-because-of-unsigned-in-scev.ll` as requested.
- The file contains 31 line(s), 1 defined function(s), 4 labelled block(s), and 1 FileCheck expectation line(s).
