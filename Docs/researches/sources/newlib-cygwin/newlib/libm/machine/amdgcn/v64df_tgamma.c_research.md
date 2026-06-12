# Research: sources/newlib-cygwin/newlib/libm/machine/amdgcn/v64df_tgamma.c

## Purpose
Implements the AMDGCN 64-lane double-precision vector implementation of `tgamma`.

## Important APIs/Data Structures
Exports `v64df_tgamma`. Important local constants are none; declared cross-file helpers are `v64df v64df_exp_aux (v64df x, v64di __mask);`, `v64df v64df_lgamma_r_aux (v64df x, v64si *signgamp, v64di __mask);`.

## Control Flow

The function starts under the active `__mask`, classifies or range-reduces each lane, computes the polynomial/hardware/helper expression for active lanes, and returns through the AMDGCN vector return macros. Thin wrapper files simply pass operation selectors to a shared auxiliary kernel; larger files contain the actual range reduction, special-value handling, and errno-setting lane branches.

## Dependencies

All AMDGCN reports in this group depend on `amdgcnmach.h` for vector types, predicate macros, constants such as NaN/infinity representations, and `DEF_*` export generation. Several kernels depend on sibling AMDGCN auxiliary functions instead of the generic scalar libm sources.

## Integration Points
Listed by AMDGCN `Makefile.inc` as part of the `v64df` vector math family. Generated variants in this file: `tgamma, df, df`.

## Risks

The main risks are lane-mask mistakes, errno side effects that should occur only for lanes reaching exceptional paths, differences from scalar fdlibm edge cases, and reliance on GCN builtins guarded by `__has_builtin`. Helper kernels shared by sine/cosine, sinh/cosh, asin/acos, atan/atan2, log/log1p, and gamma/tgamma have wider blast radius because wrapper files inherit their behavior.

## Test/Build Signals

Build signals include successful AMDGCN compilation with the required GCN builtins and no missing auxiliary symbols. Test signals should compare all lanes against scalar libm for normal values plus NaN, infinity, signed zero, subnormal, overflow/underflow, and domain-error cases while checking masked-off lanes remain inactive.
