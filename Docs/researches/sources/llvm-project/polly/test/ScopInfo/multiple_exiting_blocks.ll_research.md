# Research: sources/llvm-project/polly/test/ScopInfo/multiple_exiting_blocks.ll
## Purpose
Validates Polly ScopInfo behavior for loop-region boundary detection in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: The SCoP contains a loop with multiple exit blocks (BBs after leaving the loop). The current implementation of deriving their domain derives only a common domain for all of the exit blocks. We disabled loops with

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %N, i32 %P, i32 %Q)`.
- Important printed statements: `Stmt_if_end`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.inc`, `for.end.loopexit`, `for.end`.
- Instruction mix relevant to ScopInfo: 1 phi, 1 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The checked statement identifiers include `Stmt_if_end`, tying CFG blocks to Polly schedule domains.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 2 FileCheck directive lines. Representative expectations: `Domain :=`; `[N, P, Q] -> { Stmt_if_end[i0] : 0 <= i0 <= 1 + Q and i0 < N and (i0 < P or (P < 0 and i0 >= 2 + P)); Stmt_if_end[0] : N > 0 and ((P <= -2 a`.
