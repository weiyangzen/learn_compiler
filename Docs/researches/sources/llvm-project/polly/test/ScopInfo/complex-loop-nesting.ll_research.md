# Research: sources/llvm-project/polly/test/ScopInfo/complex-loop-nesting.ll

## Purpose
Documents SCoP modeling for a nested-loop case with current XFAIL limitations around multiple exits. Local source comments/context: The SCoP contains a loop with multiple exit blocks (BBs after leaving the loop). The current implementation of deriving their domain derives only a common domain for all of the exit blocks. We disabled loops with multiple exit blocks until this is fixed.

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: load=3, store=3, br=4, phi=2, getelementptr=3, icmp=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `XFAIL`.

## Control Flow
The IR has nested loop-style stores and loads over `A` with two loop PHIs. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Multiple exit blocks share derived domains in a way the current implementation does not fully support. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Marked `XFAIL`; FileCheck still describes expected statement domains and memory accesses. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
