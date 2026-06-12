# Research: sources/llvm-project/polly/test/ScopInfo/eager-binary-and-or-conditions.ll

## Purpose
Checks eager modeling of binary `or` and `and` branch conditions. Local source comments/context: void or(float *A, long n, long m) { for (long i = 0; i < 100; i++) { if (i < n || i < m) A[i] += i;

## Important APIs/Data Structures
- Primary IR entry: `define void @or(ptr nocapture %A, i64 %n, i64 %m) #0 {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly code generation pipeline, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=2, store=2, br=8, phi=2, getelementptr=2, icmp=6.
- Check prefixes present: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
Two functions loop from 0 to 99 and conditionally update `A[i]` under `i < n || i < m` and `i < n && i < m`. Important labels include `entry`, `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly '-passes=polly<no-default-opts>' -disable-output < %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Short-circuit conditions must become precise domains/schedules without changing eager-evaluation semantics. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Function: or` and the disjunctive domain/schedule; the second RUN verifies full Polly codegen does not fail. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
