# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_loop_used_later.ll

## Purpose
Verifies over-approximation when a value computed in a non-affine loop is later used in an array subscript. Local source comments/context: Verify that we over approximate the read access of A[j] in the last statement as j is computed in a non-affine loop we do not model. Due to the scalar accesses we are not able to distribute the outer loop, thus we do not consider the region profitable. void f(int *A, int N, int M) {

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %A, i32 %N, i32 %M) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=3, store=2, br=10, phi=4, getelementptr=4, icmp=4.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `PROFIT-NOT`.

## Control Flow
An outer loop updates `i`; an inner non-affine loop computes `j`; a later statement reads or writes `A[j]` after the modeled loop body. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-allow-nonaffine -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -polly-allow-nonaffine -polly-allow-nonaffine-branches -polly-allow-nonaffine-loops -polly-unprofitable-scalar-accs=true -polly-process-unprofitable=false '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s --check-prefix=PROFIT.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Under-approximating the final `A[j]` access would make dependence and alias reasoning unsound because `j` is not modeled precisely. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks context over parameter `N`, printed statements, scalar accesses, and an unprofitable-mode variant that should not expose a profitable SCoP. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
