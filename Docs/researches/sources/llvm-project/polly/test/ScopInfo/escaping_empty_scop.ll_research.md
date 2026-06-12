# Research: sources/llvm-project/polly/test/ScopInfo/escaping_empty_scop.ll

## Purpose
Checks scalar write modeling for values that escape from otherwise empty/split SCoP regions. Local source comments/context: void g(); int f(int *A) { int a0 = 0, a1 = 0, a2 = 0; for (int i = 0; i < 1000; i++) {

## Important APIs/Data Structures
- Primary IR entry: `define i32 @f(ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=1, br=4, phi=1, icmp=1, call=1.
- Check prefixes present: `CHECK`.

## Control Flow
A loop computes scalar values `a0`, `a1`, and `a2`, includes a split/call-like point, and returns a value. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Empty statement regions can still require scalar must-writes for values used after the SCoP. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Stmt_bb1`, `Stmt_bb2`, and `Stmt_bb3` scalar `MustWriteAccess` entries. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
