# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_many_read_only_acesses.ll

## Purpose
Ensures a large number of read-only references does not invalidate an otherwise valid SCoP. Local source comments/context: Make sure the large number of read-only accesses does not cause make us invalidate the scop. void many_read_only_accesses(float A[], float B[]) { for (long i = 0; i < 1024; i++) {

## Important APIs/Data Structures
- Primary IR entry: `define void @many_read_only_accesses(ptr %A, ptr %B) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=42, store=1, br=8, phi=2, getelementptr=42, icmp=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
Nested loops update `A[j]` using a long sum of many neighboring `B` loads. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Read-only accesses should not explode alias checks like writeable arrays; a typo in the filename preserves historical test naming. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks an empty assumed context `{ : }`, showing the many reads did not add assumptions or rejection. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
