# Research: sources/llvm-project/polly/test/ScopInfo/complex-successor-structure-3.ll

## Purpose
Checks concise domain propagation through repeated A/B/C successor chains. Local source comments/context: Check that propagation of domains from A(X) to A(X+1) will keep the domains small and concise. void f(short *restrict In, int *restrict Out) { int InV, V, Idx;

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr noalias %In, ptr noalias %Out) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`, `inbounds`.
- Structural operation counts in this file: load=29, store=19, br=28, phi=5, getelementptr=27, icmp=9.
- Check prefixes present: `A0`, `A1`, `A2`, `A3`, `A4`, `A5`, `A6`, `A7`, `A8`, `B0`, `B1`, `B2` ....

## Control Flow
Function `f` initializes values, traverses repeated condition blocks, and reaches `FINAL` with noalias input/output arrays. Important labels include `entry`, `ScopExit`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -disable-output '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Naive propagation can expand domains across each successor stage; concise reuse should keep the final statement manageable. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks empty assumed context, false invalid context, and `Stmt_FINAL` domain/schedule. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
