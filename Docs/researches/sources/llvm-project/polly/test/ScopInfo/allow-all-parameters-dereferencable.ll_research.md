# Research: sources/llvm-project/polly/test/ScopInfo/allow-all-parameters-dereferencable.ll

## Purpose
Tests the option that treats all function parameters as dereferenceable for invariant load hoisting. Local source comments/context: Check that without the option `-polly-allow-dereference-of-all-function-parameters` we do generate the runtime check. Check that we don't generate a runtime check because we treat all parameters as dereferenceable.

## Important APIs/Data Structures
- Primary IR entry: `define void @hoge(ptr noalias %arg, ptr noalias %arg1, ptr noalias %arg2, ptr %A) #0 {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly code generation pipeline, IR attributes/keywords `noalias`.
- Structural operation counts in this file: load=7, store=4, br=13, phi=2, getelementptr=1, icmp=4.
- Check prefixes present: `CODE-NOT`, `CODE-RTC`, `CODE-RTC-NEXT`, `SCOP`, `SCOP-NEXT`.

## Control Flow
Function `hoge` loads through noalias parameters and stores through `A` in loop-shaped control flow. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -disable-output -polly-invariant-load-hoisting -polly-allow-dereference-of-all-function-parameters '-passes=polly-custom<scops>' -polly-print-scops < %s 2>&1 | FileCheck %s --check-prefix=SCOP; opt %loadNPMPolly -S -polly-invariant-load-hoisting '-passes=polly<no-default-opts>' < %s 2>&1 | FileCheck %s --check-prefix=CODE-RTC; opt %loadNPMPolly -S -polly-invariant-load-hoisting -polly-allow-dereference-of-all-function-parameters '-passes=polly<no-default-opts>' < %s 2>&1 | FileCheck %s --check-prefix=CODE.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Without the option Polly must emit runtime checks; with it, those checks should disappear while preserving SCoP assumptions. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Uses `SCOP`, `CODE-RTC`, and `CODE` prefixes to compare scop output and generated IR with and without `-polly-allow-dereference-of-all-function-parameters`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
