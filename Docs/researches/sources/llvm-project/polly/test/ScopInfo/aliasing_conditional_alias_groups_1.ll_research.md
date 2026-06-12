# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_conditional_alias_groups_1.ll

## Purpose
Checks that mutually exclusive conditional accesses to `A` or `B` do not require alias groups. Local source comments/context: Check that there is no alias group because we either access A or B never both. void jd(int b, int *A, int *B) { for (int i = 0; i < 1024; i++) { if (b)

## Important APIs/Data Structures
- Primary IR entry: `define void @jd(i32 %b, ptr %A, ptr %B) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=2, store=2, br=7, phi=1, getelementptr=4, icmp=2.
- Check prefixes present: `CHECK`.

## Control Flow
The loop branches on parameter `b`; the true arm copies within `A`, the false arm copies within `B`, and the arms never execute together. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
A conservative alias grouping pass could add unnecessary runtime checks for arrays that are conditionally disjoint in control flow. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
FileCheck expects `Alias Groups (0):` from `-polly-print-scops`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
