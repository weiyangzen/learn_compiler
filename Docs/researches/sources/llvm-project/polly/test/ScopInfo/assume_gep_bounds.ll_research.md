# Research: sources/llvm-project/polly/test/ScopInfo/assume_gep_bounds.ll

## Purpose
Tests assumed context generation from inbounds GEPs for a 3D array `A[][20][30]`. Local source comments/context: void foo(float A[][20][30], long n, long m, long p) { for (long i = 0; i < n; i++) for (long j = 0; j < m; j++) for (long k = 0; k < p; k++)

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %A, i64 %n, i64 %m, i64 %p) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: store=1, br=12, phi=3, getelementptr=1, icmp=3.
- Check prefixes present: `CHECK`, `CHECK-DAG`, `CHECK-NEXT`.

## Control Flow
Three nested loops write `A[i][j][k]` for parametric `n`, `m`, and `p`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Polly must derive upper-bound assumptions for the fixed trailing dimensions without overconstraining `n`. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks assumed context constraints including `m <= 20` and `p <= 30`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
