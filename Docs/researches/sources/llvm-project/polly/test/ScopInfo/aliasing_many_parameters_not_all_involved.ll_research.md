# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_many_parameters_not_all_involved.ll

## Purpose
Checks parameter-limit accounting for alias checks when many formal parameters exist but only subsets participate per base array. Local source comments/context: Check that we allow this SCoP even though it has 10 parameters involved in possibly aliasing accesses. However, only 7 are involved in accesses through B, 8 through C and none in accesses through A. MAX8-LABEL:  Function: jd MAX8-NEXT: Region: %for.cond---%for.end

## Important APIs/Data Structures
- Primary IR entry: `define void @jd(ptr %A, ptr %B, ptr %C, i64 %p1, i64 %p2, i64 %p3, i64 %p4, i64 %p5, i64 %p6, i64 %p7, i64 %p8, i64 %p9, i64 %p10) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=15, store=1, br=4, phi=1, getelementptr=16, icmp=1.
- Check prefixes present: `MAX7`, `MAX8-LABEL`, `MAX8-NEXT`.

## Control Flow
Function `jd` has ten integer parameters plus arrays; generated GEPs use different parameter subsets for `A`, `B`, and `C` accesses. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-analysis-computeout=0 '-passes=polly-custom<scops>' -polly-print-scops -polly-rtc-max-parameters=8 -disable-output < %s | FileCheck %s --check-prefix=MAX8; opt %loadNPMPolly -polly-analysis-computeout=0 '-passes=polly-custom<scops>' -polly-print-scops -polly-rtc-max-parameters=7 -disable-output < %s | FileCheck %s --check-prefix=MAX7.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Counting all parameters globally would reject legal SCoPs; counting too few would permit overly complex runtime checks. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
`MAX8` expects a valid region while `MAX7` expects `Invalid Scop!`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
