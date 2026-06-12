# Research: sources/llvm-project/polly/test/ScopInfo/branch-references-loop-scev-with-unknown-iterations-2.ll

## Purpose
Tests a branch that references a loop SCEV when loop iterations are not statically known. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define void @f(i16 %event, ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output.
- Structural operation counts in this file: store=2, br=5, phi=1, icmp=1.
- Check prefixes present: `DETECT`, `DETECT-NEXT`, `SCOP`, `SCOP-NEXT`.

## Control Flow
A loop updates an induction value, exits through `barrier`, and then branches to a store block using the loop-derived value. Important labels include `entry`, `loop`, `barrier`, `branch`, `then`, `end`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s -check-prefix=DETECT; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=SCOP.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Detection and ScopInfo can disagree about such post-loop SCEV references if the loop count is unknown. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
`DETECT` validates region detection and `SCOP` validates the resulting SCoP statements. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
