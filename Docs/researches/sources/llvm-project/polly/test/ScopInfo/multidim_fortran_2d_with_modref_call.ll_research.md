# Research: sources/llvm-project/polly/test/ScopInfo/multidim_fortran_2d_with_modref_call.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, Fortran-style column-major/lower-bound indexing, call/mod-ref interaction inside or near the SCoP, non-affine region representation in `@ham`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: TODO: We should delinearize the accesses despite the use in a call to a readonly function. For now we verify we do not delinearize them though. NONAFFINE:         Function: ham

## Important APIs/Data Structures
- Defined IR function(s): `@ham(ptr noalias %arg, ptr noalias %arg1, ptr noalias %arg2, ptr noalias %arg3, ptr noalias %arg4)`.
- Declared callable dependency/dependencies: `@func`.
- Important printed memory objects: `MemRef_arg1`, `MemRef_tmp13`, `MemRef_arg4`, `MemRef_arg`, `MemRef_tmp7`, `MemRef_tmp8`.
- Important printed statements: `Stmt_bb12`, `Stmt_bb17`, `Stmt_bb5`.

## Control Flow
- Control labels show the modeled region shape: `bb5`, `bb11`, `bb12`, `bb16`, `bb17`, `bb27`, `bb28`, `bb31`, `bb32`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 5 load, 1 store, 4 call, 0 srem, 0 zext, 0 sext, 0 bitcast.
- FileCheck anchors the model with: `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `Assumed Context:`; `Invalid Context:`; `Domain :=`.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- External declarations/intrinsics: `@func`.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-stmt-granularity=bb`, `-polly-allow-nonaffine`, `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@ham`.
- The printed memory model exposes `MemRef_arg1`, `MemRef_tmp13`, `MemRef_arg4`, `MemRef_arg`, `MemRef_tmp7`, `MemRef_tmp8` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb12`, `Stmt_bb17`, `Stmt_bb5`, tying CFG blocks to Polly schedule domains.

## Risks
- Non-affine regions are sensitive to scalar expansion and may accidentally gain or lose scalar accesses.
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.
- Calls inside/around the region can change assumed alias/mod-ref behavior and invalid context constraints.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-modref-calls -polly-invariant-load-hoisting=true -disable-output < %s 2>&1 | FileCheck %s` | `RUN: opt %loadNPMPolly -polly-stmt-granularity=bb '-passes=polly-custom<scops>' -polly-print-scops -polly-allow-nonaffine -polly-invariant-load-hoisting=true -polly-allow-modref-calls -disable-output < %s 2>&1 | FileCheck %s --check-prefix=NONAFFINE`.
- There are 48 FileCheck directive lines. Representative expectations: `Function: ham`; `Region: %bb12---%bb28`; `Max Loop Depth:  1`; `Invariant Accesses: {`; `ReadAccess :=	[Reduction Type: NONE] [Scalar: 0]`; `[tmp14, p_1] -> { Stmt_bb12[] -> MemRef_arg1[0] };`.
