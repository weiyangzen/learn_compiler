# Research: sources/llvm-project/polly/test/ScopInfo/NonAffine/non_affine_region_guaranteed_non-entry.ll

## Purpose
Documents a non-affine subregion where a block is guaranteed to execute even though it is not the subregion entry. Local source comments/context: The SCoP contains a loop with multiple exit blocks (BBs after leaving the loop). The current implementation of deriving their domain derives only a common domain for all of the exit blocks. We disabled loops with multiple exit blocks until this is fixed.

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %A, ptr %B, ptr %C, float %b) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output.
- Structural operation counts in this file: load=2, store=1, br=10, phi=1, getelementptr=2, icmp=3.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `CHECK-NOT`, `XFAIL`.

## Control Flow
A loop enters a region with multiple branch arms, always reaches `guaranteed`, and then exits through a common region exit before incrementing. Important labels include `entry`, `for.cond`, `region_entry`, `bb2`, `bb3`, `guaranteed`, `bb5`, `bb6`, `region_exit`, `for.inc`, `return`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-allow-nonaffine-loops -polly-detect '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
The file is marked `XFAIL`; it captures current limitations around loops with multiple exit blocks and may/must-write classification inside non-affine regions. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks that the guaranteed store to `A[0]` is a `MustWriteAccess` and that no `MayWriteAccess` is emitted around it. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
