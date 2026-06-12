# Research: sources/llvm-project/polly/test/ScopInfo/bug_scev_not_fully_eval.ll

## Purpose
Ensures detection does not report a SCoP when SCEV expressions cannot be fully evaluated. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define void @compact_unitcell_edges() nounwind {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output.
- Structural operation counts in this file: store=1, br=4, phi=3, getelementptr=1, icmp=1.
- Check prefixes present: `CHECK`.

## Control Flow
A PHI-heavy loop computes a GEP/store through values whose scalar evolution remains incomplete. Important labels include `bb.nph19`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | not FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Partial SCEV evaluation could make Polly accept an invalid region. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Runs `not FileCheck` against `CHECK: SCOP:` so any printed SCoP marker fails the test. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
