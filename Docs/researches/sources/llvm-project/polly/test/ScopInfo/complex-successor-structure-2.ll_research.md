# Research: sources/llvm-project/polly/test/ScopInfo/complex-successor-structure-2.ll

## Purpose
Companion to the complex successor stress test where propagated domains stay bounded. Local source comments/context: We build a scop for the region for.body->B13. The CFG is of the following form and the branch conditions are build from "smax" SCEVs. However, in contrast to complex-success-structure.ll the smax constraints do not grow anymore after B3. This will keep the condition construction bounded.

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr nocapture readonly %indice, ptr nocapture %Output, ptr nocapture readonly %In1, ptr nocapture readonly %In2, i16 signext %var, i16 signext %var2) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `readonly`, `inbounds`.
- Structural operation counts in this file: load=52, store=36, br=28, phi=13, getelementptr=62, icmp=15.
- Check prefixes present: `CHECK-NOT`.

## Control Flow
The CFG has repeated successor blocks built from `smax`-derived conditions, but constraints stop growing after an early point. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Polly should not emit a low-complexity bailout for this bounded case, even though invariant-load handling may reject later. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `CHECK-NOT: Low complexity assumption`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
