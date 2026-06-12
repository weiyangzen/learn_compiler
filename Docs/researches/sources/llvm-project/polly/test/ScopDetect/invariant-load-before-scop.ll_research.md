# Research: sources/llvm-project/polly/test/ScopDetect/invariant-load-before-scop.ll

## Purpose
This LLVM IR file is a focused Polly regression test for invariant load handling before or inside a candidate SCoP. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: if.end79 => if.end100 Invariant Accesses:

## Important APIs/Data Structures
- IR entry point(s): `@_ZN3povL10create_rayEPNS_10Ray_StructEddi()`.
- External or intrinsic declarations: `@_ZN3pov30initialize_ray_container_stateEPNS_10Ray_StructEi()`.
- Important IR operations/data carriers: `getelementptr` (1), `load` (3), `call` (1), `unreachable` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `if.end79`, `if.end79.if.end100_crit_edge`, `if.then87`, `if.end100`, `sw.epilog`.
- Branch structure includes unconditional branch to `if.end79`; conditional on `%.b761` to `if.then87` or `if.end79.if.end100_crit_edge`; unconditional branch to `if.end100`; unconditional branch to `if.end100`; unconditional branch to `sw.epilog`.
- Irregular CFG operations are intentionally present and are part of the legality or diagnostic signal.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -match-full-lines`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- Unreachable or irregular exit paths make region construction sensitive to CFG simplification and verifier assumptions.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -match-full-lines`
- The local FileCheck expectations assert: Valid Region for Scop: if.end79 => if.end100 Invariant Accesses:

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/invariant-load-before-scop.ll` as requested.
- The file contains 84 line(s), 1 defined function(s), 6 labelled block(s), and 2 FileCheck expectation line(s).
