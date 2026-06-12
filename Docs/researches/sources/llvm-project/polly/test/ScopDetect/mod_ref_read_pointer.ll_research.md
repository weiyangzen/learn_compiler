# Research: sources/llvm-project/polly/test/ScopDetect/mod_ref_read_pointer.ll

## Purpose
This LLVM IR file is a focused Polly regression test for mod/ref classification for pointer reads and side effects. It drives Polly SCoP detection and `-polly-print-detect` output and uses the local FileCheck patterns as the acceptance criteria. The local FileCheck expectations assert: Valid Region for Scop: for.body => for.end

## Important APIs/Data Structures
- IR entry point(s): `@jd(ptr %A)`.
- External or intrinsic declarations: `@func(ptr %A)`.
- Important IR operations/data carriers: `phi` (1), `getelementptr` (1), `store` (1), `call` (2), `icmp` (1).
- The key detected data structure is a valid SCoP region, with region boundaries asserted by FileCheck.

## Control Flow
- Basic blocks visible in the file: `entry`, `for.body`, `for.inc`, `for.end`.
- Branch structure includes unconditional branch to `for.body`; unconditional branch to `for.inc`; conditional on `%exitcond` to `for.body` or `for.end`.
- PHI nodes encode loop induction variables or values merged across exits; Polly relies on those values when deriving domains and schedules.

## Dependencies
- Lit/LLVM dependencies are exactly the RUN pipelines in this file: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-allow-modref-calls '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=MODREF`; `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`.
- The test depends on the Polly new-pass-manager plugin loading through `%loadNPMPolly`.
- `FileCheck` is the oracle; behavior is judged by matching the printed Polly output or remarks.
- Declared callees/intrinsics must remain legal in the IR parser and must be classified consistently by Polly and LLVM analyses.

## Integration Points
- This file integrates with the Polly `ScopDetect` lit suite and exercises the pass behavior through LLVM `opt` rather than a standalone executable.
- It is an early legality/profitability gate: the expected region acceptance or rejection constrains what later ScopInfo and code generation phases may see.
- A valid-region check means downstream Polly analyses are expected to receive this region as a SCoP candidate.

## Risks
- The main risk is accidental drift in Polly legality rules, ScalarEvolution normalization, or FileCheck text causing a false accept/reject signal for this focused regression case.
- Because this is LLVM IR test input, opaque-pointer syntax, datalayout changes, or pass-pipeline spelling changes can also invalidate the test harness before the semantic check is reached.

## Test/Build Signals
- RUN pipeline: `opt %loadNPMPolly -aa-pipeline=basic-aa -polly-allow-modref-calls '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=MODREF`
- RUN pipeline: `opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s`
- The local FileCheck expectations assert: Valid Region for Scop: for.body => for.end
- Function attributes are present and may affect pass legality or skip behavior: `attributes #1 = { nounwind readonly }`.

## Source Notes
- Source scope for this report was limited to `sources/llvm-project/polly/test/ScopDetect/mod_ref_read_pointer.ll` as requested.
- The file contains 40 line(s), 1 defined function(s), 4 labelled block(s), and 1 FileCheck expectation line(s).
