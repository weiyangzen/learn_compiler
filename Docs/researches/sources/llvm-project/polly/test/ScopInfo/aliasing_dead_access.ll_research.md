# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_dead_access.ll

## Purpose
Ensures Polly does not create a SCoP when all candidate memory statements are dead due to an impossible inner loop. Local source comments/context: Check that we do not create a SCoP if there is no statement executed. void jd(int *A, int *B) { for (int i = 0; i < 1024; i++) for (int j = i; j < 0; j++)

## Important APIs/Data Structures
- Primary IR entry: `define void @jd(ptr %A, ptr %B) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=1, store=1, br=8, phi=2, getelementptr=2, icmp=2.
- Check prefixes present: `CHECK-NOT`.

## Control Flow
The outer loop initializes `j = i`, but the inner condition `j < 0` is never true for the modeled outer domain, so the load/store body is unreachable. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Creating contexts and alias checks for dead accesses can produce misleading or invalid SCoP output. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks that no `Context` is printed. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
