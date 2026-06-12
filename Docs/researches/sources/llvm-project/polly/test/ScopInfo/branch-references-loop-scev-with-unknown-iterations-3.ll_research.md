# Research: sources/llvm-project/polly/test/ScopInfo/branch-references-loop-scev-with-unknown-iterations-3.ll

## Purpose
Covers unknown-iteration loop SCEV branch handling with an additional parameter and BB-granularity statements. Local source comments/context: NO-NONEAFFINE:      Statements { NO-NONEAFFINE-NEXT:    	Stmt_then NO-NONEAFFINE-NEXT:            Domain := NO-NONEAFFINE-NEXT:                [p_0, p] -> { Stmt_then[] : p >= 2 + p_0 or p <= p_0 };

## Important APIs/Data Structures
- Primary IR entry: `define void @f(i16 %event, i8 %p, ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=2, br=4, phi=1, icmp=2.
- Check prefixes present: `NO-NONEAFFINE`, `NO-NONEAFFINE-NEXT`, `NONAFFINE`, `NONAFFINE-NEXT`.

## Control Flow
The branch after the loop compares a loop-carried value with parameter `p` before storing. Important labels include `entry`, `loop`, `branch`, `then`, `end`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=NONAFFINE; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-allow-nonaffine-branches=false < %s 2>&1 | FileCheck %s -check-prefix=NO-NONEAFFINE.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Disabling non-affine branches should change the domain shape but still produce a well-formed statement for the branch target. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
`NONAFFINE` and `NO-NONEAFFINE` prefixes compare domain/schedule/access output under the option toggle. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
