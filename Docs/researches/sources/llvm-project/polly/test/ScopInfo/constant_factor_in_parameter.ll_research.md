# Research: sources/llvm-project/polly/test/ScopInfo/constant_factor_in_parameter.ll

## Purpose
Ensures constant factors are kept in access functions instead of being folded into SCoP parameters. Local source comments/context: Check that the constant part of the N * M * 4 expression is not part of the parameter but explicit in the access function. This can avoid existentially quantified variables, e.g., when computing the stride. void f(int *A, int N, int M) {

## Important APIs/Data Structures
- Primary IR entry: `define void @f(i32* %A, i32 %N, i32 %M) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: store=1, br=4, phi=1, getelementptr=1, icmp=1.
- Check prefixes present: `CHECK`.

## Control Flow
Loop `i < N` stores to `A[i + N * M * 4]`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -disable-output '-passes=polly-custom<scops>' -polly-print-scops < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -disable-output '-passes=polly-custom<scops>' -polly-print-scops < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Including the `4` inside a parameter can introduce existentially quantified variables and obscure stride reasoning. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks parameter `p1: (%N * %M)` and access `MemRef_A[4p_1 + i0]`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
