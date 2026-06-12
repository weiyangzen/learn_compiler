# Research: sources/llvm-project/polly/test/ScopInfo/full-function.ll

## Purpose
Compares regular region detection with full-function SCoP detection. Local source comments/context: The file is a reduced LLVM IR regression test for Polly ScopInfo.

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %A, i32 %p) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output.
- Structural operation counts in this file: store=2, br=3, phi=2, icmp=3.
- Check prefixes present: `FULL`, `FULL-NEXT`, `WITHOUT-FULL`, `WITHOUT-FULL-NEXT`.

## Control Flow
Function `foo` has entry-like block `bb`, two loops, and a merge block, with stores controlled by parameter `p`. Important labels include `bb`, `loop.1`, `loop.2`, `merge`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-detect-full-functions < %s 2>&1 | FileCheck %s -check-prefix=FULL; opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -check-prefix=WITHOUT-FULL.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Full-function mode should choose a different region boundary than standard SCoP detection without corrupting loop domains. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
`FULL` and `WITHOUT-FULL` prefixes compare printed function/region and statement output with and without `-polly-detect-full-functions`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
