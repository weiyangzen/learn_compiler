# Research: sources/llvm-project/polly/test/ScopInfo/const_srem_sdiv.ll

## Purpose
Verifies constant signed division and remainder folding in access functions. Local source comments/context: See http://research.microsoft.com/pubs/151917/divmodnote-letter.pdf void f(long *A) { for (long i = 0; i < 10; i++) { A[8 / 3] = A[8 % 3];

## Important APIs/Data Structures
- Primary IR entry: `define void @f(ptr %D, ptr %R) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes, IR attributes/keywords `inbounds`.
- Structural operation counts in this file: load=9, store=8, br=4, phi=1, getelementptr=16, icmp=1, sdiv=8, srem=8.
- Check prefixes present: `CHECK`.

## Control Flow
A small loop performs stores such as `A[8 / 3] = A[8 % 3]` and variants with negative operands. Important labels include `entry`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
LLVM/Polly must match C/LLVM signed div-rem semantics, especially for negative constants. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks resulting accesses to indices `2`, `-2`, `1`, `-1`, `0`, `8`, and `-8` in printed ScopInfo. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
