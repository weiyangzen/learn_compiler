# Research: sources/llvm-project/polly/lib/External/isl/isl_local.c

## Purpose
`isl_local.c` implements operations on `isl_local`, the internal representation of local integer divisions as an `isl_mat`. It provides dimension queries, known/unknown div analysis, ordering, column reordering, variable movement, dependency checks, and point-vector extension.

## Important APIs/Data Structures
- `isl_local` is a typedef to `isl_mat`, declared in `isl_local.h`.
- Each div row stores denominator, constant/linear coefficients, and coefficients for other divs.
- Public/internal functions include `isl_local_get_ctx`, `isl_local_alloc_from_mat`, `isl_local_copy`, `isl_local_free`, `isl_local_dim`, `isl_local_div_is_marked_unknown`, `isl_local_div_is_known`, `isl_local_divs_known`, `isl_local_cmp`, `isl_local_var_offset`, `isl_local_reorder`, `isl_local_move_vars`, `isl_local_involves_vars`, and `isl_local_extend_point_vec`.

## Control Flow
- Dimension queries map `isl_dim_div`, `isl_dim_set`, and `isl_dim_all` onto matrix row/column counts.
- Div knownness first checks whether the denominator marker is zero, then recursively verifies any local divs referenced by the row.
- Comparison orders locals by row count, unknown status, last nonzero coefficient, and row lexicographic comparison.
- Reordering and movement transform matrix columns while preserving div rows; moving local variables themselves is rejected.
- Point extension requires all divs to be known and an integral point denominator, then appends evaluated floor-division values to the vector.

## Dependencies
- Depends on `isl/space.h`, private vector/matrix headers, `isl_reordering.h`, `isl_seq.h`, and `isl_local_private.h`.
- Uses generated range-check template `check_type_range_templ.c`.

## Integration Points
- Used by `isl_local_space.c` to implement local-space operations over an `isl_space` plus local div matrix.
- Supports affine, set/map, and point code that needs to reason about div dependencies or lift points into local coordinates.

## Risks
- Recursive `isl_local_div_is_known` assumes div dependencies are well-formed; cyclic or malformed matrices could recurse badly if other invariants fail.
- Matrix column offsets are compact and easy to miscalculate because rows include denominator and constant columns before variable coefficients.
- `isl_local_extend_point_vec` only accepts integral point vectors when divs are present, which callers must respect.

## Test/Build Signals
- Tests should cover unknown div markers, recursive knownness through dependent divs, local comparison ordering, reorder/move transformations, dependency checks, and point lifting.
- Memory-checking is useful for copy/free paths because `isl_local` is an alias over matrix ownership.
