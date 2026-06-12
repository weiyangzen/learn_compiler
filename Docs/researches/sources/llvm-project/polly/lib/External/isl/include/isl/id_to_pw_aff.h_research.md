# Research: sources/llvm-project/polly/lib/External/isl/include/isl/id_to_pw_aff.h

## Purpose
`id_to_pw_aff.h` declares a typed hmap from `isl_id` keys to `isl_pw_aff` values. It provides a public associative array for binding identifiers to piecewise affine expressions.

## Important APIs/Data Structures
The generated opaque map type is `isl_id_to_pw_aff`. The header enables parsing from strings and maps equality to `isl_id_to_pw_aff_plain_is_equal`. `try_get` returns `isl_maybe_pw_aff`, matching the included `isl/maybe_pw_aff.h`. The standard hmap operations include allocation, copy/free, context access, lookup, mutation, traversal, equality, print, dump, and `to_str`.

## Control Flow
The header sets hmap template macros for `isl_id` keys and `isl_pw_aff` values, includes `isl/hmap.h`, and undefines the macros. Runtime behavior is supplied by the hmap template implementation: hashes are computed from id keys, values are copied on lookup/traversal, and mutations consume the supplied key and piecewise affine value.

## Dependencies
Direct dependencies are `isl/id_type.h`, `isl/aff_type.h`, and `isl/maybe_pw_aff.h`. The template introduces indirect dependencies on context, maybe, printer, and hash-map implementation support. The concrete implementation depends on `isl_pw_aff` copy/free/equality/print/read operations.

## Integration Points
This map ties symbolic identifiers to affine expressions, which is useful in parameter binding, expression environments, and code generation metadata. It sits between id management from `id.h` and affine expression types from `aff_type.h`.

## Risks
The exported equality name is `plain_is_equal`, signaling syntactic or representation-level equality rather than an arbitrary semantic equivalence check. Piecewise affine values carry spaces/domains, so callers must ensure entries are meaningful in their surrounding context. Ownership is transfer-based for `set` and `drop`, and the map may be copy-on-write underneath.

## Test/Build Signals
Tests should construct maps with representative `isl_pw_aff` values, validate lookup and maybe-return behavior, compare equal and non-equal maps through `isl_id_to_pw_aff_plain_is_equal`, exercise read/print round trips, and verify that changing a copied map does not mutate the original.
