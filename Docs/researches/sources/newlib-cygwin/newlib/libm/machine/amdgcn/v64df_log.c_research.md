# Research: sources/newlib-cygwin/newlib/libm/machine/amdgcn/v64df_log.c

## Purpose
Implements the AMDGCN 64-lane double-precision vector implementations of `log` and `log1p`.

## Important APIs/Data Structures
Exports `v64df_log`, `v64df_log1p`. Important local constants are `a`, `b`, `C1`, `C2`; declared cross-file helpers are `v64si v64df_finite (v64df);`, `v64si v64df_isnan (v64df);`.

## Control Flow
Control flow follows the translated scalar libm algorithm under lane masks: classify special values, return per-lane exceptional results with `VECTOR_RETURN`, perform range reduction or helper calls for still-active lanes, and merge the final vector result.

## Dependencies
Depends on `amdgcnmach.h` for vector types, fdlibm-style bit operations, constants, errno handling, and masked branch macros. Some files also depend on AMDGCN builtins guarded by `__has_builtin`.

## Integration Points
Listed by AMDGCN `Makefile.inc` as part of the `v64df` vector math family. Generated variants in this file: `log, df, df`, `log1p, df, df`.

## Risks
Main risks are lane-mask mistakes, scalar-to-vector translation drift, process-wide `errno` for per-lane errors, and precision differences from the scalar source algorithm. Helper routines must agree on auxiliary names and mask conventions.

## Test/Build Signals
Build signal is successful AMDGCN compilation with required builtins and no unresolved `*_aux` helpers. Tests should use mixed-lane vectors covering normal values, zeros, infinities, NaNs, domain errors, and branch-boundary inputs.
