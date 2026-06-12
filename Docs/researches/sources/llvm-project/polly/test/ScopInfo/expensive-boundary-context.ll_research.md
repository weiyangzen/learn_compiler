# Research: sources/llvm-project/polly/test/ScopInfo/expensive-boundary-context.ll

## Purpose
Guards against constructing very expensive boundary contexts. Local source comments/context: Function Attrs: nounwind uwtable

## Important APIs/Data Structures
- Primary IR entry: `define void @hoge() {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, Polly SCoP detection output, IR attributes/keywords `inbounds`, `unreachable`.
- Structural operation counts in this file: load=52, br=31, getelementptr=23, icmp=15, switch=1.
- Check prefixes present: `CHECK-NOT`.

## Control Flow
A large branch/switch-like function loads many values and computes many comparisons without stores. Important labels include `bb`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-detect -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Boundary-context simplification can dominate analysis time or emit huge assumed contexts. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `CHECK-NOT: Assumed Context:`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
