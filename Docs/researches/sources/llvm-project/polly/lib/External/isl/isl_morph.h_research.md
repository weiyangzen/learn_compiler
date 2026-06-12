# Research: sources/llvm-project/polly/lib/External/isl/isl_morph.h

## Purpose
Declares the private/public-ish morphism interface used inside ISL for affine basic-set transformations and compression.

## Important APIs/Data Structures
The central data structure is `struct isl_morph`, containing a refcount, domain and range basic sets, and forward/inverse `isl_mat` affine maps. The header declares allocation, copy/free, identity, applicability checks, space accessors, dimension queries, dimension removal, parameter projection, composition/inversion, debug printing, compression constructors, morph application to basic sets/sets, and vector mapping.

Observed local symbols/macros: ISL_MORHP_H, isl_morph, isl_morph_get_ctx, isl_morph_alloc, isl_morph_copy, isl_morph_identity, isl_morph_free, isl_morph_check_applies, isl_morph_get_dom_space, isl_morph_get_ran_space, isl_morph_get_var_multi_aff, isl_morph_dom_dim, isl_morph_ran_dim, isl_morph_remove_dom_dims, isl_morph_remove_ran_dims, isl_morph_dom_params, isl_morph_ran_params, isl_morph_compose.

## Control Flow
The header has no runtime flow, but it defines the ownership contract through `__isl_take`, `__isl_keep`, and `__isl_give` annotations. Callers pass fully owned domain/range/map/inverse values to allocation and receive consuming transforms for compose/apply operations.

## Dependencies
Direct includes or include-time dependencies visible in this file: stdio.h, isl/id_type.h, isl/space.h, isl/mat.h, isl/set.h.

## Integration Points
It integrates with `isl/id_type.h`, `isl/space.h`, `isl/mat.h`, and `isl/set.h`; implementation lives in `isl_morph.c` and callers use it to couple set-space metadata with matrix transformations.

## Risks
Risks are API misuse around ownership and assuming the header is public ABI. The include guard typo (`ISL_MORHP_H`) is stable but easy to duplicate incorrectly if copied.

## Test/Build Signals
Build signal is successful inclusion from C and C++ contexts. Tests are indirect through morph compression and set preimage behavior.
