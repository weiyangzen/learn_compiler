# Research: sources/llvm-project/polly/test/ScopInfo/error-blocks-2.ll

## Purpose
Checks invariant load hoisting around error blocks and conditional validity. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define void @f(i32 %N, ptr noalias %valid, ptr noalias %ptr, ptr noalias %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`, `inbounds`.
- Structural operation counts in this file: load=4, store=2, br=7, phi=1, getelementptr=1, icmp=2, call=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
The function loads a validity flag and pointer-derived value, calls on an error path, and stores through `A`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Invariant accesses from error-controlled blocks need correct execution contexts to avoid hoisting invalid loads. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks invariant accesses for `valid`, `ptr_addr`, and related execution contexts under `-polly-invariant-load-hoisting=true`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
