# Research: sources/llvm-project/polly/test/ScopInfo/multidim_fold_constant_dim_zero.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, call/mod-ref interaction inside or near the SCoP in `@hoge`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: REQUIRES: asserts This test case at some point crashed Polly due to a 'division by zero' when trying to fold the constant dimension into outer dimension.

## Important APIs/Data Structures
- Defined IR function(s): `@hoge([0 x [0 x i8]]* noalias %arg)`.
- Declared callable dependency/dependencies: `@llvm.memset.p0i8.i64`.
- Important printed memory objects: `MemRef_arg`.
- Important printed statements: `Stmt_bb2`.

## Control Flow
- Control labels show the modeled region shape: `bb1`, `bb2`, `bb5`, `bb6`.
- Instruction mix relevant to ScopInfo: 0 phi, 3 getelementptr, 0 load, 1 store, 1 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `Assumed Context:`; `Invalid Context:`; `Domain :=`; `Schedule :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@llvm.memset.p0i8.i64`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-debug`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@hoge`.
- The printed memory model exposes `MemRef_arg` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb2`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -debug -disable-output < %s 2>&1 | FileCheck %s`.
- There are 23 FileCheck directive lines. Representative expectations: `Assumed Context:`; `{  : false }`; `Invalid Context:`; `{  : false }`; `Arrays {`; `i8 MemRef_arg[*][0]; // Element size 1`.
