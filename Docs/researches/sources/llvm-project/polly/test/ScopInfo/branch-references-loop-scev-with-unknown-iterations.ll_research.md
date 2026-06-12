# Research: sources/llvm-project/polly/test/ScopInfo/branch-references-loop-scev-with-unknown-iterations.ll

## Purpose
Baseline test for a branch using a loop SCEV with unknown trip count. Local source comments/context: NO-NONEAFFINE: Statements { NO-NONEAFFINE-NEXT: 	Stmt_then NO-NONEAFFINE-NEXT:         Domain := NO-NONEAFFINE-NEXT:             [p_0] -> { Stmt_then[] : p_0 <= -2 or p_0 >= 0 };

## Important APIs/Data Structures
- Primary IR entry: `define void @f(i16 %event, ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output.
- Structural operation counts in this file: store=1, br=4, phi=1, icmp=1.
- Check prefixes present: `NO-NONEAFFINE`, `NO-NONEAFFINE-NEXT`, `NONAFFINE-NOT`.

## Control Flow
A loop advances a PHI, then a post-loop branch decides whether to store into `A`. Important labels include `entry`, `loop`, `branch`, `then`, `end`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=NONAFFINE; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output -polly-allow-nonaffine-branches=false < %s 2>&1 | FileCheck %s -check-prefix=NO-NONEAFFINE.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
With non-affine branches enabled, the region may be rejected or represented differently; with them disabled, the affine fallback domain must be correct. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
`NONAFFINE` checks absence of unwanted output and `NO-NONEAFFINE` checks the `Stmt_then` domain over `p_0`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
