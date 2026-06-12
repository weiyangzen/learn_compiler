# Research: sources/llvm-project/polly/test/ScopInfo/nested-loops.ll
## Purpose
Validates Polly ScopInfo behavior for Polly SCoP detection and printed access metadata in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes.

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr nocapture %a)`.
- Important printed memory objects: `MemRef_a`.
- Important printed statements: `Stmt_body`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.i`, `for.j`, `body`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 0 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_a` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_body`, tying CFG blocks to Polly schedule domains.

## Risks
- The main risk is textual drift in Polly SCoP printing that either hides a modeling regression or requires the FileCheck expectations to be updated intentionally.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 9 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_body`; `Domain :=`; `{ Stmt_body[i0, i1] : 0 <= i0 <= 2046 and 0 <= i1 <= 1022 };`; `Schedule :=`; `{ Stmt_body[i0, i1] -> [i0, i1] };`.
