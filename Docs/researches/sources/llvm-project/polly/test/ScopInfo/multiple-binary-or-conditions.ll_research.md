# Research: sources/llvm-project/polly/test/ScopInfo/multiple-binary-or-conditions.ll
## Purpose
Validates Polly ScopInfo behavior for Polly SCoP detection and printed access metadata in `@or`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void or(float *A, long n, long m) { for (long i = 0; i < 100; i++) { if (i < n || i < m || i > p)

## Important APIs/Data Structures
- Defined IR function(s): `@or(ptr nocapture %A, i64 %n, i64 %m, i64 %p)`.
- Important printed statements: `Stmt_if_then`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.body`, `for.inc`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@or`.
- The checked statement identifiers include `Stmt_if_then`, tying CFG blocks to Polly schedule domains.
- A secondary `polly<no-default-opts>` run acts as an integration smoke test for the broader Polly pipeline.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly '-passes=polly<no-default-opts>' -disable-output < %s`.
- There are 4 FileCheck directive lines. Representative expectations: `Function: or`; `Stmt_if_then`; `Domain :=`; `[n, m, p] -> { Stmt_if_then[i0] : 0 <= i0 <= 99 and (i0 > p or i0 < m or i0 < n) };`.
