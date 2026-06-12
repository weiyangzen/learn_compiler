# Research: sources/llvm-project/polly/test/ScopInfo/multidim_fortran_2d_params.ll
## Purpose
Validates Polly ScopInfo behavior for multidimensional array access modeling, Fortran-style column-major/lower-bound indexing, parameter extraction and affine expression printing in `@blam`. The file is a lit regression test whose FileCheck directives pin the expected context, statements, schedules, memory accesses, invalid context, or rejection signal emitted by `-polly-print-scops`/related Polly passes. Source comment signal: subroutine init_array(ni, nj, pi, pj, a) implicit none double precision, dimension(nj, ni) :: a

## Important APIs/Data Structures
- Defined IR function(s): `@blam(ptr noalias %arg, ptr noalias %nj, ptr noalias %arg2, ptr noalias %arg3, ptr noalias %a)`.
- Important printed memory objects: `MemRef_a`.
- Important printed statements: `Stmt_bb17`.

## Control Flow
- Control labels show the modeled region shape: `bb5`, `bb11`, `bb12`, `bb16`, `bb17`, `bb31`, `bb32`, `bb35`, `bb36`.
- Instruction mix relevant to ScopInfo: 2 phi, 1 getelementptr, 6 load, 1 store, 0 call, 0 srem, 0 zext, 0 sext, 0 bitcast.

## Dependencies
- LLVM `opt` with `%loadNPMPolly` and Polly custom pass pipelines from the `RUN:` lines.
- LLVM FileCheck validates the printed SCoP text and, for some tests, transformed IR labels.
- The target datalayout in the IR fixes pointer and element-size interpretation for access modeling.
- Important Polly/opt flags: `-polly-invariant-load-hoisting=true`, `-S`.

## Integration Points
- Lives under `polly/test/ScopInfo`, so it integrates with LLVM lit as a Polly ScopInfo regression test rather than production code.
- The IR entry point(s) under test are `@blam`.
- The printed memory model exposes `MemRef_a` to Polly consumers such as dependence analysis and code generation tests.
- The checked statement identifiers include `Stmt_bb17`, tying CFG blocks to Polly schedule domains.

## Risks
- Dimension folding, parameter ordering, or subscript decomposition can change printed `MemRef_*` shapes and invalidate downstream Polly assumptions.

## Test/Build Signals
- RUN command(s): `RUN: opt %loadNPMPolly '-passes=polly-custom<scops>' -polly-print-scops -disable-output -polly-precise-fold-accesses -polly-invariant-load-hoisting=true < %s 2>&1 | FileCheck %s`.
- There are 1 FileCheck directive lines. Representative expectations: `[tmp9, nj_loaded2, tmp20, tmp19] -> { Stmt_bb17[i0, i1] -> MemRef_a[-1 + tmp20 + i0, nj_loaded2 + tmp19 + i1] : i1 < -tmp19; Stmt_bb17[i0, i`.
