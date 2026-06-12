# Research: sources/llvm-project/polly/test/ScopInfo/complex_domain_binary_condition.ll

## Purpose
Covers complex binary-condition domains formed from loaded values and scale-like parameters. Local source comments/context: Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Primary IR entry: `define void @bc_multiply(ptr readonly %n1, i32 %scale) #0 {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `readonly`, `inbounds`.
- Structural operation counts in this file: load=3, br=5, phi=2, getelementptr=4, icmp=7.
- Check prefixes present: `CHECK`.

## Control Flow
Function `bc_multiply` uses several loads, GEPs, and integer comparisons to build branch domains. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Binary condition simplification can become too complex and should trigger Polly's low-complexity guard. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks a false low-complexity assumption. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
