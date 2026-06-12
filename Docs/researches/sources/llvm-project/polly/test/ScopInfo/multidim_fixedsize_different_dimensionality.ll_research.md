# Research: sources/llvm-project/polly/test/ScopInfo/multidim_fixedsize_different_dimensionality.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, phi/scalar dependency modeling in `@first_higher_dimensional`, `@first_lower_dimensional`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: #define N 400 void first_higher_dimensional(float A[][N]) { for (long i = 0; i < N; i++)

## Important APIs/Data Structures
- Defined IR function(s): `@first_higher_dimensional(ptr %A)`; `@first_lower_dimensional(ptr %A, ptr %B)`.
- Important printed memory objects: `MemRef_A`, `MemRef_B`.
- Important printed statements: `Stmt_bb7`, `Stmt_bb17`, `Stmt_bb26`.

## Control Flow
- Control labels show the modeled region shape: `bb4`, `bb5`, `bb6`, `bb7`, `bb12`, `bb14`, `bb15`, `bb17`, `bb23`, `bb24`, `bb25`, `bb26`, `bb32`, `bb34`, ... .
- Instruction mix relevant to ScopInfo: 8 phi, 6 getelementptr, 8 load, 6 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=    [Reduction Type: NONE] [Scalar: 0]`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@first_higher_dimensional`, `@first_lower_dimensional`.
- The printed memory model exposes `MemRef_A`, `MemRef_B` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb7`, `Stmt_bb17`, `Stmt_bb26`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 62 FileCheck directive lines. Representative expectations: `Statements {`; `Stmt_bb7`; `Domain :=`; `{ Stmt_bb7[i0, i1] : 0 <= i0 <= 399 and 0 <= i1 <= 399 };`; `Schedule :=`; `{ Stmt_bb7[i0, i1] -> [0, i0, i1] };`.
