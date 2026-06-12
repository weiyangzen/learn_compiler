# Research: sources/llvm-project/polly/lib/External/isl/isl_morph.c

## Purpose
Implements ISL morphisms: affine, invertible transformations between basic-set spaces used for compression, parameter transformations, and application of those transformations to sets and vectors.

## Important APIs/Data Structures
Important APIs include `isl_morph_alloc/copy/dup/cow/free`, dimension and space accessors, `isl_morph_get_var_multi_aff`, domain/range dimension removal, parameter projection, identity and empty morph construction, variable/parameter/full compression, morph application to basic sets and sets, composition/inversion, and vector mapping. `struct isl_morph` stores `dom`, `ran`, `map`, and `inv` with a reference count.

Observed local symbols/macros: isl_morph_get_ctx, isl_morph_alloc, isl_morph_copy, isl_morph_dup, isl_morph_cow, isl_morph_free, identity_on_parameters, isl_morph_get_var_multi_aff, isl_morph_peek_dom_space, isl_morph_get_dom_space, check_space_match, isl_morph_check_applies, isl_morph_get_ran_space, isl_morph_dom_dim, isl_morph_ran_dim, isl_morph_remove_dom_dims, isl_morph_remove_ran_dims, isl_morph_dom_params.

## Control Flow
Control flow keeps `map` and `inv` paired. Compression routines inspect equalities, build matrix subviews, compute compression matrices, extend them across untouched dimensions, then return a morph with a constrained domain and universe range. Application converts the inverse matrix into an anonymous multi-aff, moves parameters into set dimensions, computes a preimage, resets the result space, and intersects the range. Composition multiplies maps in forward order and inverses in reverse order, then composes domain/range constraints.

## Dependencies
Direct includes or include-time dependencies visible in this file: isl_map_private.h, isl_aff_private.h, isl_morph.h, isl_seq.h, isl_mat_private.h, isl_space_private.h, isl_equalities.h, isl_id_private.h, isl_aff_private.h, isl_vec_private.h.

## Integration Points
This file integrates `isl_mat` algebra with `isl_basic_set`, `isl_set`, `isl_space`, `isl_aff`, `isl_multi_aff`, equality detection, and identifier handling. It is a bridge between linear algebra routines and higher-level set simplification/compression.

## Risks
Risks include matrix/map inverse mismatch, accepting morphisms that change parameters where callers require identity-on-parameters, incorrect dimension offsets while dropping parameters or set dimensions, and violating assumptions about gaussed/no-local basic sets in compression paths.

## Test/Build Signals
Build signals are successful compilation against private map, aff, matrix, vector, and equality headers. Tests should cover empty domains, identity morphs, parameter compression rejection cases, full compression preserving semantics, composition/inversion round trips, tuple-id preservation, and applying morphs to sets with parameters.
