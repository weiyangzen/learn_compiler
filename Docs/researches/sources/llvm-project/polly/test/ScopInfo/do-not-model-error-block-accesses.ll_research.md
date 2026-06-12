# Research: sources/llvm-project/polly/test/ScopInfo/do-not-model-error-block-accesses.ll

## Purpose
Regression for crashes caused by trying to model memory accesses in error blocks. Local source comments/context: Check that we do not crash on this input. Earlier this indeed crashed as we tried to model the access functions in an error block. Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Primary IR entry: `define void @FORMAT3_4() {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `unreachable`.
- Structural operation counts in this file: load=1, br=3, call=1.
- Check prefixes present: none.

## Control Flow
The function has a load/call-like error path ending in unreachable control. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Error blocks removed from the SCoP can still contain instructions that look like memory accesses. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
The RUN line has no FileCheck; successful `-polly-print-scops` completion is the signal. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
