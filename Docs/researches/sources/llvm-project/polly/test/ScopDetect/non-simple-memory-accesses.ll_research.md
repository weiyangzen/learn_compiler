# Research: sources/llvm-project/polly/test/ScopDetect/non-simple-memory-accesses.ll

## Purpose
This LLVM IR file is a focused Polly regression test for memory references that are not simple affine accesses. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid

## Important APIs/Data Structures
- IR entry point(s): `@blam107()`.
- External or intrinsic declarations: `@foo55()`.
- Important IR operations/data carriers: `load` (1), `call` (1), `unreachable` (1).

## Control Flow
- Basic blocks visible in the file: `bb`, `bb1`, `bb2`, `bb3`.
- Branch structure includes unconditional branch to `bb1`; conditional on `false` to `bb2` or `bb3`; unconditional branch to `bb3`.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.

## Risks
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/non-simple-memory-accesses.ll` as requested.
- The file contains 29 line(s), 1 defined function(s), 4 labelled block(s), and 1 FileCheck expectation line(s).
