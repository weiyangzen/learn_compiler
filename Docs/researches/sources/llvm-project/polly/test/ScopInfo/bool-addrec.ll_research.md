# Research: sources/llvm-project/polly/test/ScopInfo/bool-addrec.ll

## Purpose
Tests AST generation for boolean addrecurrences used as branch conditions. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %a, i32 %x) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly AST printing, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: store=3, br=6, phi=1, getelementptr=3, icmp=3.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
A 20000-iteration loop has two conditional stores guarded by the same parity-like boolean recurrence. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -disable-output '-passes=polly-custom<ast>' -polly-print-ast -polly-process-unprofitable < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Boolean SCEV/addrec handling can be misprinted or duplicated incorrectly in the generated AST. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
AST checks require `if (c0 % 2 == 0)` before both `Stmt_if_then` and `Stmt_if_then5`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
