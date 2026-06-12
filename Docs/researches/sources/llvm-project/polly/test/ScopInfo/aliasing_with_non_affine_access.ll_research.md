# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_with_non_affine_access.ll

## Purpose
Checks runtime alias guard generation for fixed-size, variable-size, and non-affine memset-like accesses. Local source comments/context: @test1 Make sure we generate the correct aliasing check for a fixed-size memset operation. @test2 Make sure we generate the correct aliasing check for a variable-size memset operation.

## Important APIs/Data Structures
- Primary IR entry: `define void @test1(ptr %ppIdxInfo) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly AST printing, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=6, store=1, br=12, phi=1, getelementptr=3, icmp=2, call=3.
- Check prefixes present: `CHECK`.

## Control Flow
Three small functions include calls and pointer arithmetic; the first two have analyzable ranges and the third is intentionally non-affine. Important labels include `entry`, `entry`, `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<ast>' -polly-print-ast -polly-process-unprofitable -polly-allow-nonaffine -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Non-affine memory intrinsics can crash AST/alias generation or produce wrong bounds in runtime checks. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
AST checks look for disjointness tests such as `&MemRef_tmp0[15] <= &MemRef_tmp1[0]` and the variable `n` bound variant. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
