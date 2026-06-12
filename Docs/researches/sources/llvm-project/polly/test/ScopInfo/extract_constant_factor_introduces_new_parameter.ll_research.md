# Research: sources/llvm-project/polly/test/ScopInfo/extract_constant_factor_introduces_new_parameter.ll

## Purpose
Regression for constant-factor extraction from SCEV expressions introducing unregistered parameters. Local source comments/context: Verify that -polly-scops does not crash. At some point this piece of code crashed as we extracted from the SCEV expression: ((8 * ((%a * %b) + %c)) + (-8 * %a))' the constant 8, which resulted in the new expression:

## Important APIs/Data Structures
- Primary IR entry: `define void @barney(ptr %arg, ptr %arg1, ptr %arg2, ptr %arg3, i32 %a, i32 %b, i32 %c) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=1, br=3, getelementptr=2.
- Check prefixes present: `CHECK`.

## Control Flow
Function `barney` computes GEPs from `%a`, `%b`, and `%c` using expressions like `8 * ((a*b)+c) - 8*a`. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<detect>' -polly-print-detect -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Factoring out constants can create a new expression parameter such as `(-1 + b) * a` that ScopInfo has not registered. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Detection checks `Valid Region for Scop: bb10 => bb16`; `-polly-print-scops` must also not crash. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
