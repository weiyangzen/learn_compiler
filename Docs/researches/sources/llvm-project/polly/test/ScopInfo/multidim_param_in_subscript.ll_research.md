# Research: sources/llvm-project/polly/test/ScopInfo/multidim_param_in_subscript.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, parameter extraction and affine expression printing in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: void foo(long n, float A[][n]) { for (long i = 0; i < 100; i++) for (long j = 0; j < n; j++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i64 %n, ptr %A)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_body3`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc8`, `for.end10`.
- Instruction mix relevant to ScopInfo: 2 phi, 2 getelementptr, 2 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body3`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 4 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[n] -> {  :  }`; `ReadAccess :=       [Reduction Type: NONE] [Scalar: 0]`; `[n] -> { Stmt_for_body3[i0, i1] -> MemRef_A[i0, -1 + n - i1] };`.
