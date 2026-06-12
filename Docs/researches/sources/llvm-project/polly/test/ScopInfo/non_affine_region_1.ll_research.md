# Research: sources/llvm-project/polly/test/ScopInfo/non_affine_region_1.ll
## Purpose
Validates Polly ScopInfo behavior for non-affine region representation in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Verify only the incoming scalar x is modeled as a read in the non-affine region. void f(int *A, int b) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %b)`.
- Important printed memory objects: `MemRef_x_1__phi`, `MemRef_A`.
- Important printed statements: `Stmt_bb3`, `Stmt_bb7`, `Stmt_bb8`, `Stmt_bb10__TO__bb18`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb3`, `bb4`, `bb7`, `bb8`, `bb10`, `bb15`, `bb18`, `bb19`, `bb21`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 1 load, 1 store, 0 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 1]`; `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-allow-nonaffine`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_x_1__phi`, `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb3`, `Stmt_bb7`, `Stmt_bb8`, `Stmt_bb10__TO__bb18`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-allow-nonaffine '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 34 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_bb3`; `Domain :=`; `[b] -> { Stmt_bb3[i0] : 0 <= i0 <= 1023 and i0 < b };`; `Schedule :=`; `[b] -> { Stmt_bb3[i0] -> [i0, 2] };`.
