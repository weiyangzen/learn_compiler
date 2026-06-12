# Research: sources/llvm-project/polly/test/ScopInfo/multidim_2d_parametric_array_static_loop_bounds.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, parameter extraction and affine expression printing in `@foo`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: Derived from the following code: void foo(long n, long m, double A[n][m]) { for (long i = 0; i < 100; i++)

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i64 %n, i64 %m, ptr %A)`.
- Important printed memory objects: `MemRef_A`.
- Important printed statements: `Stmt_for_j`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.i`, `for.j`, `for.i.inc`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 0 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Domain :=`; `Schedule :=`; `MustWriteAccess :=    [Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`.
- The printed memory model exposes `MemRef_A` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_j`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 12 FileCheck directive lines. Representative expectations: `Assumed Context:`; `[m] -> {  : m >= 150 }`; `p0: %m`; `Statements {`; `Stmt_for_j`; `Domain :=`.
