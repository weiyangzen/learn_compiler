# Research: sources/llvm-project/polly/test/ScopInfo/exit-phi-1.ll

## Purpose
Checks exit PHI handling when the same PHI value is also used inside the SCoP. Local source comments/context: Check for correct code generation of exit PHIs, even if the same PHI value is used again inside the the SCoP. Note that if.else113 is removed from the SCoP because it is never executed. CODEGEN:      polly.merge_new_and_old:

## Important APIs/Data Structures
- Primary IR entry: `define void @_ZN6soplex14SPxAggregateSM9eliminateERKNS_7SVectorEd(ptr nocapture readonly %A) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly code generation pipeline, IR attributes/keywords `readonly`.
- Structural operation counts in this file: load=2, store=1, br=5, phi=4.
- Check prefixes present: `CHECK`, `CHECK-NEXT`, `CODEGEN`, `CODEGEN-NEXT`.

## Control Flow
A reduced C++-mangled function contains PHIs around `for.body` and an exit merge, with one dead block omitted from the SCoP. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s; opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly<no-default-opts>' -S < %s 2>&1 | FileCheck %s --check-prefix=CODEGEN.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Exit PHIs need final reload/merge values without generating inconsistent scalar accesses. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
ScopInfo checks arrays including `MemRef_up_3_ph`; codegen checks `polly.merge_new_and_old` and the PHI merge. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
