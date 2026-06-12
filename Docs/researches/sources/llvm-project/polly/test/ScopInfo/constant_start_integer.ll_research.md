# Research: sources/llvm-project/polly/test/ScopInfo/constant_start_integer.ll

## Purpose
Checks access modeling for loops whose start expression is a constant-stride integer addrecurrence. Local source comments/context: void foo(float *input) { for (int j = 0; j < 8; j++) { //SCoP begin for (int i = 0; i < 63; i++) {

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr nocapture %input) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=1, store=1, br=4, phi=2, getelementptr=2, icmp=2.
- Check prefixes present: `CHECK`, `CHECK-NOT`.

## Control Flow
An outer loop over blocks of 64 elements encloses an inner loop copying `input[j*64+i+1]` to `input[j*64+i]` squared. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The addrecurrence base should become one parameter, not a cascade of redundant parameters. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `p0: {0,+,256}<%for.cond1.preheader>`, `CHECK-NOT: p1`, and the read/write offsets `1 + 64p_0 + i0` and `64p_0 + i0`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
