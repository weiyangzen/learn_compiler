# Research: sources/llvm-project/polly/test/ScopInfo/aliasing_many_arrays_to_compare.ll

## Purpose
Stresses runtime alias grouping with four writable arrays and a configurable maximum arrays-per-group limit. Local source comments/context: void foo(float *A, float *B, float *C, float *D) { for (long i = 0; i < 100; i++) { A[i]++; B[i]++;

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %A, ptr %B, ptr %C, ptr %D) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=4, store=4, br=4, phi=1, getelementptr=4, icmp=1.
- Check prefixes present: `FOUND`, `IGNORED-NOT`.

## Control Flow
A fixed loop independently increments `A[i]`, `B[i]`, `C[i]`, and `D[i]`. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=FOUND; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output -polly-rtc-max-arrays-per-group=3 < %s 2>&1 | FileCheck %s --check-prefix=IGNORED.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Changing `-polly-rtc-max-arrays-per-group` should affect whether the SCoP is found or ignored without changing the source IR. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Uses `FOUND` for the default run and `IGNORED` with `-polly-rtc-max-arrays-per-group=3`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
