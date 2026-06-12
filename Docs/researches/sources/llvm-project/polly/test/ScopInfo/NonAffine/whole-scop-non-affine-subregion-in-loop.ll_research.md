# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/whole-scop-non-affine-subregion-in-loop.ll

## Purpose
Regression coverage for a past memory leak when the whole SCoP is a non-affine subregion in a loop. Local source comments/context: Regression test that triggered a memory leak at some point (24947).

## Important APIs/Data Structures
- Primary IR entry: `define void @snrm2() {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: br=7, fcmp=1.
- Check prefixes present: none.

## Control Flow
The `snrm2` body is mostly control flow with a floating comparison and loop-like branches rather than substantive memory accesses. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The main failure mode is analysis lifetime/resource handling rather than a textual SCoP mismatch. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
The RUN line invokes `-polly-print-scops` without FileCheck patterns; successful completion without crash/leak symptoms is the test signal. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
