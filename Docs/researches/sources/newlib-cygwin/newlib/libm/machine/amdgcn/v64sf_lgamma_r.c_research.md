# Research: sources/newlib-cygwin/newlib/libm/machine/amdgcn/v64sf_lgamma_r.c

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/amdgcn/v64sf_lgamma_r.c` implements the AMDGCN vectorized `lgammaf_r` path for reentrant single-precision log-gamma. It adapts Newlib/libm scalar algorithms to 64-lane GCN vector types so OpenMP/offload math code can call a lane-masked libm routine.

## Important APIs/Data Structures

- Main symbol/function family: `lgammaf_r`.
- Vector data types: `v64sf` results, `v64sf`/`v64df` inputs as applicable, and `v64si` lane masks.
- Macro interface: `DEF_VS_MATH_FUNC` wraps the implementation in the AMDGCN calling convention; `DEF_VARIANTS` emits public and auxiliary variants when applicable.
- Important helpers/data: Sun fdlibm coefficient tables, `v64sf_sin_pif`, `v64sf_cosf_aux`, `v64sf_sinf_aux`, and `v64sf_logf_aux`. It also exposes an `_aux` form through the macro machinery for masked calls from sibling vector kernels.

## Control Flow

The function starts under the active `__mask`, classifies or range-reduces each lane, computes the polynomial/hardware/helper expression for active lanes, and returns through the AMDGCN vector return macros. Thin wrapper files simply pass operation selectors to a shared auxiliary kernel; larger files contain the actual range reduction, special-value handling, and errno-setting lane branches.

## Dependencies

All AMDGCN reports in this group depend on `amdgcnmach.h` for vector types, predicate macros, constants such as NaN/infinity representations, and `DEF_*` export generation. Several kernels depend on sibling AMDGCN auxiliary functions instead of the generic scalar libm sources.

## Integration Points

These files plug into Newlib's `libm/machine/amdgcn` specialization. Scalar math names are made available as vector entry points and masked auxiliary calls, allowing other vector kernels to compose operations without falling back to per-lane scalar calls.

## Risks

The main risks are lane-mask mistakes, errno side effects that should occur only for lanes reaching exceptional paths, differences from scalar fdlibm edge cases, and reliance on GCN builtins guarded by `__has_builtin`. Helper kernels shared by sine/cosine, sinh/cosh, asin/acos, atan/atan2, log/log1p, and gamma/tgamma have wider blast radius because wrapper files inherit their behavior.

## Test/Build Signals

Build signals include successful AMDGCN compilation with the required GCN builtins and no missing auxiliary symbols. Test signals should compare all lanes against scalar libm for normal values plus NaN, infinity, signed zero, subnormal, overflow/underflow, and domain-error cases while checking masked-off lanes remain inactive.
