# Research: sources/llvm-project/polly/test/ScopInfo/complex-expression.ll

## Purpose
Tests bailout behavior for high-arity `SCEVSMax`-like expressions. Local source comments/context: This test case has an SCEVSMax expression with a very high arity. The piecewise affine function we would create for it would have a huge amount of conjuncts, thus it would take a lot of time creating and handling it. This ensures we bail out for really complex expressions:

## Important APIs/Data Structures
- Primary IR entry: `define i32 @foo(ptr nocapture readonly %src1, ptr nocapture readonly %src2, ptr nocapture %score, ptr nocapture %max, i32 %n) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `readonly`, `inbounds`.
- Structural operation counts in this file: load=23, store=2, br=6, phi=2, getelementptr=22, icmp=23.
- Check prefixes present: `CHECK`.

## Control Flow
Function `foo` loads many values from input arrays, compares them, and updates score/max outputs. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Converting a large max expression to piecewise affine form could create too many conjuncts. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Low complexity assumption: { : false }` with invariant load hoisting enabled. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
