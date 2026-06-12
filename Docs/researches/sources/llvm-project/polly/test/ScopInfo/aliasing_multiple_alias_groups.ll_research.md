# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_multiple_alias_groups.ll

## Purpose
Compares alias grouping with no AA pipeline and with TBAA for separate integer and float access groups. Local source comments/context: void jd(int *Int0, int *Int1, float *Float0, float *Float1) { for (int i = 0; i < 1024; i++) { Int0[i] = Int1[i]; Float0[i] = Float1[i];

## Important APIs/Data Structures
- Primary IR entry: `define void @jd(ptr nocapture %Int0, ptr nocapture readonly %Int1, ptr nocapture %Float0, ptr nocapture readonly %Float1) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `readonly`, `inbounds`.
- Structural operation counts in this file: load=2, store=2, br=2, phi=1, getelementptr=4, icmp=1.
- Check prefixes present: `NOAA`, `NOAA-DAG`, `NOAA-NEXT`, `TBAA`, `TBAA-DAG`, `TBAA-NEXT`, `TBBA`.

## Control Flow
One loop copies `Int1[i]` to `Int0[i]` and `Float1[i]` to `Float0[i]`, using TBAA metadata. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -aa-pipeline= < %s 2>&1 | FileCheck %s --check-prefix=NOAA; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -aa-pipeline=tbaa < %s 2>&1 | FileCheck %s --check-prefix=TBAA.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Alias analysis configuration changes the number and composition of runtime groups; metadata loss would merge unrelated groups. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
The `NOAA` and `TBAA` check prefixes validate different printed alias group structures. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
