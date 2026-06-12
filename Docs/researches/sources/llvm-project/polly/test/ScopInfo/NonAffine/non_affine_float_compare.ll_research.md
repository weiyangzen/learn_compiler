# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_float_compare.ll

## Purpose
Exercises a non-affine branch condition produced by a floating-point equality comparison between neighboring elements. Local source comments/context: void f(float *A) { for (int i = 0; i < 1024; i++) if (A[i] == A[i - 1]) A[i]++;

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=3, store=1, br=6, phi=1, getelementptr=3, icmp=1, fcmp=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
A fixed 1024-iteration loop loads `A[i]` and `A[i - 1]`, branches on `fcmp oeq`, and conditionally increments `A[i]`. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-allow-nonaffine-branches '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
If Polly treats the floating comparison as affine integer control, it can produce an invalid domain instead of a guarded non-affine subregion. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks function `f`, region `%bb1---%bb14`, one loop level, and the statement/access form printed by `-polly-print-scops` with non-affine branches enabled. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
