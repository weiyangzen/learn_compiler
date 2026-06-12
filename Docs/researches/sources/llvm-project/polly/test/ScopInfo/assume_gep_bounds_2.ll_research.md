# Research: sources/llvm-project/polly/test/ScopInfo/assume_gep_bounds_2.ll

## Purpose
Extends inbounds GEP assumption derivation across two noalias arrays and two loop nests. Local source comments/context: void foo(float A[restrict][20], float B[restrict][20], long n, long m, long p) { for (long i = 0; i < n; i++) for (long j = 0; j < m; j++)

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr noalias %A, ptr noalias %B, i64 %n, i64 %m, i64 %p) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`, `inbounds`.
- Structural operation counts in this file: store=2, br=16, phi=4, getelementptr=2, icmp=4.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
The first nest writes `A[i][j]` under `n` and `m`; the second writes `B[i][j]` under `m` and `p`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -aa-pipeline=basic-aa '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-precise-inbounds < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Precise inbounds mode must keep conditional assumptions, especially when `n <= 0` avoids the first nest. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `[n, m, p] -> { : p <= 20 and (n <= 0 or (n > 0 and m <= 20)) }`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
