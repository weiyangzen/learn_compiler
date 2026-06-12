# Research: sources/llvm-project/polly/test/ScopInfo/exit_phi_accesses.ll

## Purpose
Ensures PHI nodes only create PHI accesses and not unnecessary scalar accesses, especially for exit-node PHIs. Local source comments/context: Check that PHI nodes only create PHI access and nothing else (e.g. unnecessary SCALAR accesses). In this case, for a PHI in the exit node, hence there is no PHI ReadAccess.

## Important APIs/Data Structures
- Primary IR entry: `define float @foo(float %sum, ptr %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: br=3, phi=4, icmp=1.
- Check prefixes present: `CHECK`, `CHECK-LABEL`, `CHECK-NEXT`.

## Control Flow
Function `foo` has header/body/exit blocks and PHIs that carry a floating sum to the exit. Important labels include `entry`, `header`, `body`, `exit`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Mixing PHI and scalar access kinds can break dependence analysis and codegen for exit values. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Stmt_header` and related scalar PHI write access output, with no PHI read access for the exit node. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
