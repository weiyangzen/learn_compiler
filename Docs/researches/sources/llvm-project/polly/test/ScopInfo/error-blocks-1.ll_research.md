# Research: sources/llvm-project/polly/test/ScopInfo/error-blocks-1.ll

## Purpose
Tests invalid-context modeling for loop iterations that enter an error block. Local source comments/context: void f(); void g(int *A, int N) { for (int i = 0; i < N; i++) { if (i > 512) {

## Important APIs/Data Structures
- Primary IR entry: `define void @g(ptr %A, i32 %N) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=2, store=2, br=6, phi=1, getelementptr=2, icmp=2, call=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
A loop over `N` calls `f()` and increments `A[i]` when `i > 512`, otherwise follows normal control. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Iterations reaching the error block should be excluded from the modeled SCoP by an invalid context. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks context over `N`, empty assumed context, invalid context `N >= 514`, and the remaining statement/accesses. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
