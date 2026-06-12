# Research: sources/llvm-project/polly/test/ScopInfo/div_by_zero.ll

## Purpose
Ensures division by zero in an access expression prevents statement modeling. Local source comments/context: void f(int *A, int N) { for (int i = 0; i < N; i++) A[i / 0]++; }

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %A, i32 %N) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=1, store=1, br=4, phi=1, getelementptr=1, icmp=1, sdiv=1.
- Check prefixes present: `CHECK-NOT`.

## Control Flow
A parametric loop attempts to increment `A[i / 0]`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Modeling the undefined division as a valid affine expression would create invalid memory accesses. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks no `Statement` is printed. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
