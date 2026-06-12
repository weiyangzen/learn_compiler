# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_loop_condition.ll

## Purpose
Covers a non-affine inner while-loop condition driven by memory `C[i]` inside an affine outer loop. Local source comments/context: void f(int *A, int *C) { for (int i = 0; i < 1024; i++) { while (C[i]) A[i]++;

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %A, ptr %C) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=2, store=1, br=7, phi=1, getelementptr=2, icmp=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `NO-REDUCTION-NOT`, `PROFIT-NOT`.

## Control Flow
The outer loop runs 1024 iterations; each iteration may spin in an inner loop while `C[i]` is nonzero and increments `A[i]`. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops -polly-process-unprofitable=false '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=PROFIT; opt %loadNPMPolly -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops -polly-detect-reductions=false '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=NO-REDUCTION.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Profitability and reduction settings can hide or expose the SCoP; the test protects against accepting non-affine loop control only under one option mix. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Runs detection/scop printing with non-affine branches and loops, plus `PROFIT` and `NO-REDUCTION` prefixes that assert no unwanted SCoP appears for those modes. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
