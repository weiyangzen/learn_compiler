# Research: sources/llvm-project/polly/test/ScopDetect/simple_loop_with_param.ll

## Purpose
This LLVM IR file is a focused Polly regression test for simple parametric loop bounds. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr noalias %A, i64 %N, ptr noalias %init_ptr)`.
- Important IR operations/data carriers: `phi` (3), `getelementptr` (1), `load` (1), `store` (1), `icmp` (2).

## Control Flow
- Basic blocks visible in the file: `entry`, `for.i`, `entry.next`, `for.j`, `for.i.end`, `return`.
- Branch structure includes unconditional branch to `for.i`; unconditional branch to `entry.next`; unconditional branch to `for.j`; conditional on `%exitcond.j` to `for.i.end` or `for.j`; conditional on `%exitcond.i` to `return` or `for.i`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PHI`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=PHI`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/simple_loop_with_param.ll` as requested.
- The file contains 50 line(s), 1 defined function(s), 6 labelled block(s), and 0 FileCheck expectation line(s).
