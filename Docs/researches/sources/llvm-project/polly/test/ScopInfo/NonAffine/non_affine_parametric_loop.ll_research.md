# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_parametric_loop.ll

## Purpose
Tests non-affine array indexing `A[INDEX[i]]` in a parametric loop with noalias arrays. Local source comments/context: void foo(long n, double A[], int INDEX[]) { for (long i = 0; i < n; i++) A[INDEX[i]] = i; }

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(i64 %n, ptr noalias %A, ptr noalias %INDEX) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`, `inbounds`.
- Structural operation counts in this file: load=1, store=1, br=2, phi=1, getelementptr=2, icmp=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
A single `0 <= i < n` loop loads `INDEX[i]` and stores the induction value through the indexed `A` location. Important labels include `entry`, `for.body`, `for.end`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -aa-pipeline=basic-aa -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The loop domain is affine while the write access is not; Polly must separate legal schedule/domain modeling from non-affine memory access modeling. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks parameter `p0: %n`, `Stmt_for_body` domain `[n] -> { ... 0 <= i0 < n }`, schedule, read access to `INDEX`, and write access to `A`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
