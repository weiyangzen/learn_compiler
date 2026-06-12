# Research: sources/llvm-project/polly/test/ScopInfo/exit-phi-2.ll

## Purpose
Ensures no `MK_ExitPHI` read access is emitted for a specific exit-edge PHI shape. Local source comments/context: Check that there is no MK_ExitPHI READ access.

## Important APIs/Data Structures
- Primary IR entry: `define void @local_book_besterror() {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: load=1, br=5, phi=1, fcmp=1.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
Function `local_book_besterror` has nested loop labels, an `fcmp`, and an exit critical-edge block using a scalar PHI. Important labels include `entry`, `for.body64`, `for.body74`, `for.cond71.for.end85_crit_edge`, `if.end92`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Creating a read for the exit PHI would duplicate or misclassify scalar data flow. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Stmt_for_cond71_for_end85_crit_edge` and its scalar read of `MemRef_bestf_011`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
