# Research: sources/llvm-project/polly/test/ScopInfo/complex-branch-structure.ll

## Purpose
Checks that very complex branch structures cause Polly to bail out with a low-complexity assumption instead of spending excessive time. Local source comments/context: We build a scop of the following form to check that the domain construction does not take a huge amount of time, but that we instead just bail out. loop.header /    |    \ \

## Important APIs/Data Structures
- Primary IR entry: `define void @foo(ptr %A, ptr %B, ptr %C, ptr %D, ptr %E,`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: load=25, store=25, br=30, phi=1, icmp=16, switch=1.
- Check prefixes present: `CHECK`.

## Control Flow
A loop header fans into many A/B/C-style branch blocks, loads, stores, and a switch-like successor pattern. Important labels include `entry`, `loop.header`, `A0`, `A2`, `A4`, `A1`, `A3`, `B0`, `B2`, `B4`, `B1`, `B3` .... The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -pass-remarks-analysis=polly-scops '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Domain construction can grow combinatorially when each successor adds constraints. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
Checks `Low complexity assumption: { : false }` under `-pass-remarks-analysis=polly-scops`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
