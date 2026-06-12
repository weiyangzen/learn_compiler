# Research: sources/llvm-project/polly/test/ScopInfo/delinearize-together-all-data-refs.ll

## Purpose
Tests that all data references are delinearized together into the same multidimensional array shape. Local source comments/context: void foo(long n, long m, long o, double A[n][m][o]) { for (long i = 0; i < n-3; i++) for (long j = 4; j < m; j++) for (long k = 0; k < o-7; k++) {

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(i64 %n, i64 %m, i64 %o, ptr nocapture %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: store=2, br=9, phi=3, getelementptr=2, icmp=6.
- Check prefixes present: `CHECK`.

## Control Flow
Three nested loops write `A[i+3][j-4][k+7]` and `A[i][0][k]` in a VLA-like `A[n][m][o]` layout. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Delinearizing references independently could infer incompatible array shapes for the same base pointer. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `double MemRef_A[*][%m][%o]` and both 3D access functions. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
