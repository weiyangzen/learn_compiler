# Research: sources/llvm-project/polly/test/ScopInfo/multidim_fold_constant_dim.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, phi/scalar dependency modeling in `@foo`, `@foo_overflow`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: struct com { double Real; double Img;

## Important APIs/Data Structures
- Defined IR function(s): `@foo(i64 %n, ptr %A)`; `@foo_overflow(i64 %n, ptr nocapture %O)`.
- Type definitions: `%struct.com = type { double, double }`; `%struct.com2 = type { [20000000000 x double] }`.
- Important printed memory objects: `MemRef_A`, `MemRef_O`.
- Important printed statements: `Stmt_for_body3`.

## Control Flow
- Control labels show the modeled region shape: `entry`, `for.cond`, `for.body`, `for.cond1`, `for.body3`, `for.inc`, `for.end`, `for.inc7`, `for.end9`, `entry`, `for.cond.cleanup`, `for.body`, `for.cond.cleanup3`, `for.body4`.
- Instruction mix relevant to ScopInfo: 4 phi, 8 getelementptr, 4 load, 2 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Domain :=`; `Schedule :=`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@foo`, `@foo_overflow`.
- The printed memory model exposes `MemRef_A`, `MemRef_O` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_for_body3`, tying CFG blocks to Polly schedule domains.

## Risks
- Phi placement and loop-carried values can be mis-modeled as memory-like scalar dependencies or missed reloads.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output < %s 2>&1 | FileCheck %s`.
- There are 17 FileCheck directive lines. Representative expectations: `Arrays {`; `double MemRef_A[*][(2 * %n)]; // Element size 8`; `}`; `Stmt_for_body3`; `Domain :=`; `[n] -> { Stmt_for_body3[i0, i1] : 0 <= i0 <= 99 and 0 <= i1 <= 999 };`.
