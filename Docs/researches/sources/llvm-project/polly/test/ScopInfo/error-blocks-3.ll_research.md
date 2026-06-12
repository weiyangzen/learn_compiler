# Research: sources/llvm-project/polly/test/ScopInfo/error-blocks-3.ll

## Purpose
Ensures `-polly-detect-keep-going` still rejects SCoPs with values defined in error blocks. Local source comments/context: The instruction %idxprom = sext i32 %call to i64 uses an argument that is inside and error block. Since error blocks are removed from the SCoP, the argument is not available. Polly currently

## Important APIs/Data Structures
- Primary IR entry: `define void @g(ptr %A, i32 %N) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=2, store=2, br=7, phi=1, getelementptr=2, icmp=2, call=4.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `S`.

## Control Flow
A call result in an error block is sign-extended and used in a GEP/store after the error block is removed. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -polly-detect-keep-going -polly-allow-nonaffine -disable-output < %s | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The derived `%idxprom` depends on unavailable error-block data, so accepting the region would be unsound. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks the analysis header for `for.cond => for.end` followed by `Invalid Scop!`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
