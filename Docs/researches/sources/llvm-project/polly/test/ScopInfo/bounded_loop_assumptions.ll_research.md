# Research: sources/llvm-project/polly/test/ScopInfo/bounded_loop_assumptions.ll

## Purpose
Validates assumptions for a loop whose inner exit condition can be unbounded for one parameter value. Local source comments/context: The assumed context is tricky here as the equality test for the inner loop allows an "unbounded" loop trip count. We assume that does not happen, thus if N <= 1 the outer loop is not executed and we are done, if N >= 3 the equality test in the inner exit condition will trigger at some point and,

## Important APIs/Data Structures
- Primary IR entry: `define i32 @jd(ptr noalias %A, i32 %x, i32 %N) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`, `inbounds`.
- Structural operation counts in this file: load=1, br=8, phi=5, getelementptr=1, icmp=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
Function `jd` has an outer loop over `N` and an inner equality-based loop whose termination fails for `N == 2`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
If Polly does not mark `N = 2` invalid, it may model an unbounded loop as a finite polyhedral domain. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks empty assumed context and invalid context `[N] -> { : N = 2 }`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
