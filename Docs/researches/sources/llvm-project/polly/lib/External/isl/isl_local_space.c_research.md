# Research: sources/llvm-project/polly/lib/External/isl/isl_local_space.c

## Purpose
`isl_local_space.c` implements `isl_local_space`, an isl space paired with local integer division definitions. It is the central ownership and transformation layer for affine expressions and sets/maps that include local divs.

## Important APIs/Data Structures
- `struct isl_local_space` has a reference count, `isl_space *dim`, and `isl_mat *div`.
- Allocation/lifetime APIs include `isl_local_space_alloc_div`, `isl_local_space_alloc`, `isl_local_space_from_space`, `copy`, `dup`, `cow`, and `free`.
- Query APIs include context/hash, set/params checks, equality/comparison, dimension counts, offsets, names/ids, div extraction, knownness, active-variable discovery, and involvement checks.
- Transformation APIs include set tuple/name/id updates, reset/realign, add/replace/swap/merge/sort divs, intersect local spaces, domain/range/from-domain, add/drop/insert/move dims, lift/lifting, substitute equalities/sequences/affines, preimage under multi-aff, wrapped reverse, flatten, wrap, and point lifting.

## Control Flow
- Most mutators begin with `isl_local_space_cow` to enforce copy-on-write before replacing `dim` or `div`.
- Space and local components can be temporarily taken/restored to allow in-place updates when the local-space reference is unique.
- Div merging expands old div rows into a combined matrix and records expansion maps for callers.
- Lifting adds local variables as explicit dimensions and intersects with constraints derived from the local div definitions.
- Substitution rewrites div rows by eliminating or plugging in affine expressions, then normalizes common factors.
- Preimage under a multi-affine first aligns the input divs, copies divs from the mapping, and appends transformed div definitions from the original local space.

## Dependencies
- Depends on private context, id, map, space, matrix, affine, vector, point headers, `isl_seq.h`, and `isl_local.h`.
- Uses low-level set/map functions such as `isl_basic_set_from_local_space`, `isl_basic_set_lift`, `isl_basic_map_swap_div`, and `isl_map_inline_foreach_basic_map`.
- Relies on `isl_local.c` for raw div-matrix queries and transformations.

## Integration Points
- This file underpins `isl_aff`, `isl_pw_aff`, set/map local-div handling, div sorting/merging, point lifting, and LP objective alignment.
- `isl_lp.c` calls `isl_merge_divs` when aligning divs between a basic set and an objective affine expression.
- Public local-space APIs declared elsewhere use this implementation for callers that manipulate domains and affine spaces.

## Risks
- Column-offset calculations are complex because local-space coefficient vectors include constants, parameters, in/out/set dimensions, and divs.
- Copy-on-write take/restore patterns require callers not to mutate a partially taken local space except through the matching restore/free path.
- Unknown divs restrict extraction and equality; functions must distinguish marked-unknown from recursively unknown.
- Some constraints checks temporarily mutate constants in div rows while comparing, so restoration must remain exact.
- Preimage, substitution, and dim moves touch both `isl_space` and div matrices; inconsistencies can corrupt later affine/set operations.

## Test/Build Signals
- Tests should cover allocation/refcounting, dim insertion/drop/move, div add/swap/sort/merge/intersection, unknown div handling, extracting div affines, lifting sets/points, substitutions, preimage under multi-aff, wrapping/reversing, and equality/hash behavior.
- Sanitizers are important because most transformations compose ownership-heavy matrix, space, set, point, and affine objects.
