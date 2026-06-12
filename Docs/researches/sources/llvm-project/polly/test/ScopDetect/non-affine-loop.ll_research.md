# Research: sources/llvm-project/polly/test/ScopDetect/non-affine-loop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for loop bounds or control that Polly cannot model as affine. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The file has no explicit FileCheck expectation lines beyond the RUN pipeline, so the lit signal is primarily crash-free execution or verifier behavior.

## Important APIs/Data Structures
- IR entry point(s): `@f(ptr %A)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (2), `load` (2), `store` (1), `icmp` (1).

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb5`, `bb9`, `bb10`.
- Branch structure includes unconditional branch to `bb1`; conditional on `%tmp4` to `bb5` or `bb10`; unconditional branch to `bb9`; unconditional branch to `bb1`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=REJECTNONAFFINELOOPS`; `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINELOOPS`; `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=false -polly-allow-nonaffine '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINEREGIONSANDACCESSES`; plus 2 more.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- ScalarEvolution and non-affine modelling changes can alter whether the access is represented as a parameterized relation, boxed statement, or invalid region.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=false '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=REJECTNONAFFINELOOPS`
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=true '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINELOOPS`
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=false -polly-allow-nonaffine '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINEREGIONSANDACCESSES`
- RUN pipeline: `opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops=true -polly-allow-nonaffine '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s --check-prefix=ALLOWNONAFFINELOOPSANDACCESSES`
- The absence of explicit CHECK content means a successful run without crashes or verifier errors is the key signal.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/non-affine-loop.ll` as requested.
- The file contains 50 line(s), 1 defined function(s), 5 labelled block(s), and 0 FileCheck expectation line(s).
