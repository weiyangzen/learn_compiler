# Research: sources/llvm-project/polly/test/ScopInfo/cfg_consequences.ll

## Purpose
Exhaustively checks domain consequences from a grid of branch predicates. Local source comments/context: void consequences(int *A, int bool_cond, int lhs, int rhs) { BC: *A = 0; if (bool_cond) S_BC:     *A = 0;

## Important APIs/Data Structures
- Primary IR entry: `define void @consequences(ptr %A, i32 %bool_cond, i32 %lhs, i32 %rhs) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: store=24, br=25, icmp=8.
- Check prefixes present: `BC`, `CHECK`, `CHECK-NEXT`, `EQ`, `M_BC`, `M_EQ`, `M_NEG_BC`, `M_NEQ`, `M_SGE`, `M_SGT`, `M_SLE`, `M_SLT` ....

## Control Flow
Function `consequences` writes through `A` before, inside, and after branches for boolean, equality, inequality, and signed comparison cases. Important labels include `entry`, `exit`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Constraint propagation through CFG edges can lose negated or merged consequences, producing wrong domains for later statements. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Large FileCheck block validates domains, schedules, and writes for statement families such as `BC`, `S_EQ`, `M_SLT`, and negative variants. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
