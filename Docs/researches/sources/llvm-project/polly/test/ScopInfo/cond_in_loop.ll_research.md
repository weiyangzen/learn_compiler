# Research: sources/llvm-project/polly/test/ScopInfo/cond_in_loop.ll

## Purpose
Checks region selection when a loop contains a parameter-dependent branch. Local source comments/context: void f(long a[], long N, long M) { long i, j, k; for (j = 0; j < M; ++j) if (N > j)

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr nocapture %a, i64 %N, i64 %M) nounwind {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=3, br=5, phi=1, getelementptr=2, icmp=3.
- Check prefixes present: `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
For each `j < M`, the code stores either `a[j]` or values from an alternate path depending on `N > j`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The branch is affine but affects whether the whole `%bb---%return` region remains a SCoP. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks function label `f` and region `%bb---%return`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
