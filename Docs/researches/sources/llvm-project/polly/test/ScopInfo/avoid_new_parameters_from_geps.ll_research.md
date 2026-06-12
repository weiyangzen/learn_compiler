# Research: sources/llvm-project/polly/test/ScopInfo/avoid_new_parameters_from_geps.ll

## Purpose
Guards against introducing unnecessary SCoP parameters from GEP expressions. Local source comments/context: Check that we do no introduce a parameter here that is actually not needed. Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Primary IR entry: `define void @common() #0 {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`, `unreachable`.
- Structural operation counts in this file: br=8, phi=2, getelementptr=1, icmp=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
The function contains a small region around `%for.body58---%land.lhs.true` with a GEP and unreachable edge shape. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Creating a parameter from a GEP-only expression would pollute context, arrays, and generated assumptions. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks an empty context/assumed/invalid context and printed statement region without extra parameters. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
