# Research: sources/llvm-project/polly/test/ScopInfo/phi_condition_modeling_1.ll
## Purpose
Validates Polly ScopInfo behavior for phi/scalar dependency modeling in `@f`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void f(int *A, int c, int N) { int tmp; for (int i = 0; i < N; i++) {

## Important APIs/Data Structures
- Defined IR function(s): `@f(ptr %A, i32 %c, i32 %N)`.
- Important printed memory objects: `MemRef_tmp_0__phi`, `MemRef_A`.
- Important printed statements: `Stmt_bb6`, `Stmt_bb7`, `Stmt_bb8`.

## Control Flow
- Control labels show the modeled region shape: `bb2`, `bb4`, `bb6`, `bb7`, `bb8`, `bb10`, `bb11`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 0 load, 1 store, 0 call, 0 srem, 0 zext, 2 sext, 0 bitcast.
- FileCheck anchors the model with: `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`; `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`; `ReadAccess := [Reduction Type: NONE] [Scalar: 1]`; `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@f`.
- The printed memory model exposes `MemRef_tmp_0__phi`, `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb6`, `Stmt_bb7`, `Stmt_bb8`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 20 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_bb6`; `Access`; `MustWriteAccess :=  [Reduction Type: NONE] [Scalar: 1]`; `[N, c] -> { Stmt_bb6[i0] -> MemRef_tmp_0__phi[] };`; `Access`.
