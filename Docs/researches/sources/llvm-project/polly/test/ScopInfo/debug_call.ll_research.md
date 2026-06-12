# Research: sources/llvm-project/polly/test/ScopInfo/debug_call.ll

## Purpose
Ensures calls to a configured debug function are accepted inside SCoP detection. Local source comments/context: Check that the call to dbg_printf is accepted as a debug-function.

## Important APIs/Data Structures
- Primary IR entry: `define void @func(i32 %n) {`
- Main test interfaces: LLVM IR constructs, `opt` with `%loadNPMPolly`, `polly-custom<scops>` or related Polly custom passes, `FileCheck` prefixes.
- Structural operation counts in this file: br=5, phi=1, icmp=1, call=2.
- Check prefixes present: `CHECK`, `CHECK-NEXT`.

## Control Flow
A simple loop calls `dbg_printf`/debug-like functionality while preserving affine loop structure. Important labels include `entry`, `for`, `body`, `inc`, `exit`, `return`. The control-flow shape is intentionally reduced to the paths needed for Polly's region, domain, statement, and memory-access modeling.

## Dependencies
The test depends on LLVM `opt`, the Polly new-pass-manager test plugin loader `%loadNPMPolly`, and LLVM lit substitutions that provide `FileCheck`. It also depends on Polly analyses used by the requested RUN lines: opt %loadNPMPolly -polly-debug-func=dbg_printf '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s -match-full-lines.

## Integration Points
This file integrates with Polly's `ScopDetection`, `ScopInfo`, runtime alias/context construction, and, when requested by the RUN lines, AST or code-generation printing. It is part of the `polly/test/ScopInfo` regression suite and should be run through LLVM lit rather than as standalone IR.

## Risks
Ordinary calls can invalidate SCoPs; debug calls must be ignored/accepted only when explicitly named. Because the file is a minimized regression, small IR changes can alter block names, statement granularity, check-prefix matching, or whether Polly treats a path as an error/non-affine/invalid region.

## Test/Build Signals
RUN uses `-polly-debug-func=dbg_printf`; checks `Stmt_body` domain `[n] -> { 0 <= i0 < n }`. The expected build signal is that the listed `opt` pipelines finish and all FileCheck expectations for this file pass; for files with no explicit checks, non-crashing completion is the regression signal.
