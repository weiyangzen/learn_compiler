# Research: sources/llvm-project/polly/test/ScopInfo/granularity_same_name.ll

## Purpose
Checks stable statement naming across statement granularity modes and LLVM-name printing modes. Local source comments/context: Check that the statement has the same name, regardless of how the basic block is split into multiple statements. Note that %unrelatedA and %unrelatedB can be put into separate statements, but are removed because those have no side-effects.

## Important APIs/Data Structures
- Primary IR entry: `define void @func(i32 %n, ptr noalias nonnull %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `noalias`.
- Structural operation counts in this file: store=1, br=5, phi=1, icmp=1.
- Check prefixes present: `BB`, `BB-NEXT`, `IDX`, `IDX-NEXT`.

## Control Flow
A loop contains named labels and side-effect-free unrelated instructions that may be split or removed. Important labels include `entry`, `for`, `body`, `inc`, `exit`, `return`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb -polly-use-llvm-names=0 '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines -check-prefix=IDX; opt %loadNPMPolly -polly-stmt-granularity=bb -polly-use-llvm-names=1 '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines -check-prefix=BB; opt %loadNPMPolly -polly-stmt-granularity=scalar-indep -polly-use-llvm-names=0 '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines -check-prefix=IDX ....

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Changing granularity should not produce inconsistent statement names for the surviving side-effecting statement. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Four RUN lines cover `bb` and `scalar-indep` granularity with `-polly-use-llvm-names` on and off, checked by `IDX` and `BB` prefixes. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
