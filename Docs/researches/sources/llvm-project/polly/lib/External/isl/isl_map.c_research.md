# Research: sources/llvm-project/polly/lib/External/isl/isl_map.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_3665aee68fec_0001: lines 1-9846
- chunk_9a751ac8934b_0002: lines 9847-16004

## Synthesized Findings

### chunk_3665aee68fec_0001 lines 1-9846

# Chunk Research: chunk_3665aee68fec_0001

Source path: `sources/llvm-project/polly/lib/External/isl/isl_map.c`
Line range: 1-9846

## Scope

This chunk covers the first 9,846 lines of `isl_map.c`, the main implementation file for isl map, set, basic map, and basic set operations used by Polly's vendored isl copy. The code implements most of the public and internal manipulation APIs for Presburger sets and relations up through emptiness/equality entry points, ending inside `isl_basic_set_check_equal_space`.

The file treats `isl_basic_set`, `isl_set`, and many set operations as aliases or wrappers around `isl_basic_map` and `isl_map`. Conversions such as `bset_to_bmap`, `bset_from_bmap`, `set_to_map`, and `set_from_map` are central: a set is represented as a map with no input dimensions and set dimensions stored in output/range positions.

## APIs And Data Defined

Major API groups visible in this chunk:

- Dimension and offset queries: `isl_basic_map_dim`, `isl_map_dim`, `isl_set_dim`, tuple dimension helpers, total dimension helpers, constraint count helpers, variable/coefficient offset helpers, and tuple/parameter compatibility checks.
- Space and identifier accessors/mutators: `*_peek_space`, `*_get_space`, tuple name/id setters and resetters, dimension name/id accessors, `*_find_dim_by_name`, `*_find_dim_by_id`, and `*_reset_user`.
- Local space and div extraction: `isl_basic_map_get_divs`, `isl_basic_map_get_local_space`, `isl_basic_map_from_local_space`, `isl_basic_map_div_is_known`, `isl_basic_map_mark_div_unknown`, `isl_basic_map_compute_divs`, and set/map wrappers.
- Allocation and ownership: `isl_basic_map_alloc_space`, `isl_basic_map_alloc`, `isl_basic_set_alloc_space`, `isl_map_alloc_space`, copy/dup/free functions, copy-on-write helpers, grow helpers, and constructors for empty, universe, natural-universe, identity, positive orthant, and half-spaces.
- Constraint storage operations: allocation, freeing, dropping, and adding equality/inequality rows; inequality-to-equality conversion; constraint negation; fix and bound APIs; and constraint filtering by involved dimensions.
- Dimension mutation and projection: drop, eliminate, remove, insert, add, move, project out, project onto, project all parameters, project selected parameters, and set projection-to-map APIs.
- Div cleanup and quantifier-related logic: removing divs involving dimensions, bounds insertion before Fourier-Motzkin, modulo-pattern detection/substitution, unknown div removal, redundant div dropping callers, and explicit div computation through lexicographic optimization.
- Map/set relational operations: intersection, domain/range intersection, factor intersection, union, disjoint union, apply domain/range, reverse, wrapped reverse, domain/range extraction, domain/range maps, underlying/overlying set conversions, sum, negation, floordiv, lexicographic order maps, lexicographic min/max, dimension min/max, deltas, delta maps, translation maps, and identity maps.
- Predicates: rational/integer status, rational-point detection, parameter-domain tests, involvement checks, local-variable checks, transformation checks, tuple equality, space tuple equality, subset/equality tests, and empty/plain-empty tests.

Important local data structures and state:

- `isl_basic_map` stores `ctx`, `dim`, reference count, flags, allocated constraint storage (`block`, `block2`), row-pointer arrays (`ineq`, `eq`, `div`), capacities (`c_size`, `extra`), active counts (`n_eq`, `n_ineq`, `n_div`), and optional cached `sample`.
- `isl_map` stores `ctx`, reference count, space, flags, number/capacity of basic maps, basic-map array `p`, and cached simple hulls.
- `struct isl_detect_mod_data` carries temporary state for modulo-pattern detection: the examined variable position, matching lower-bound inequality indexes, modulus factors `m` and `n`, and temporary integer `sum`.
- Constraint rows use the standard isl coefficient layout: constant column first, followed by parameters, input dimensions, output/set dimensions, and local variables/divs. Div definition rows carry a denominator/knownness slot plus an affine expression over dimensions and earlier/later divs.

## Control Flow

The dominant control-flow pattern is copy-on-write followed by row/space transformation:

1. Validate non-null input and dimension ranges with generated `check_type_range_templ.c` helpers or explicit checks.
2. Align or compare spaces and parameters when combining maps/sets.
3. Convert set wrappers to map/basic-map representation when possible.
4. Cow mutable objects with `isl_basic_map_cow` or `isl_map_cow`.
5. Rebuild or mutate coefficient arrays, often through `isl_dim_map` remapping.
6. Simplify, gauss-eliminate, drop redundant divs, finalize, or unmark caches/normalization depending on the operation.
7. On error, release all taken inputs and return `NULL`, `isl_bool_error`, `isl_size_error`, `isl_stat_error`, or `-1` according to API convention.

Map-level functions usually iterate over `map->p[i]`, apply the corresponding basic-map operation, and then update map-space metadata. Examples include `isl_map_drop`, `isl_map_project_out`, `isl_map_fix_val`, `isl_map_remove_divs`, `isl_map_insert_dims`, and `isl_map_move_dims`.

Binary operations expand over disjunct pairs. `isl_map_apply_range`, `isl_map_sum`, and `map_intersect_set` allocate a result with capacity `left->n * right->n`, then add pairwise basic-map results. Union concatenates disjuncts and conditionally preserves or clears `ISL_MAP_DISJOINT`.

Projection and div handling are the most complex flows:

- For rational basic maps, projection can call removal/Fourier-Motzkin style elimination directly.
- For integer basic maps, projected dimensions are moved to the last non-div columns, then converted into existentially quantified div rows by `insert_div_rows`.
- Divs that depend on removed variables are processed from the end; explicit bounds may be inserted before eliminating them.
- A special modulo-detection path sorts constraints, looks for paired inequalities matching nested modulo structure, and substitutes an affine modulo expression instead of simply removing divs.
- Unknown div computation sorts known divs ahead of unknowns, turns known dimensions into parameters, uses parametric integer programming/lexopt to compute explicit representations, then restores the original local-space shape.

Lexicographic optimization has two generated-template front ends. For a single disjunct, it delegates directly to basic-map lexopt. For multiple disjuncts, the map result is computed as a piecewise multi-affine object and converted back to a map to avoid excessive domain splitting.

## State And Data Effects

This chunk mutates in-memory isl objects, but it follows isl's ownership annotations:

- `__isl_take` inputs are consumed on both success and failure.
- `__isl_keep` inputs are borrowed and usually copied before mutation.
- `__isl_give` results transfer ownership to the caller.
- Reference counts govern sharing; non-final or single-reference objects may be mutated directly, while shared objects are duplicated before mutation.

Flags are important cached-state and invariant markers:

- Basic-map operations clear flags such as `ISL_BASIC_MAP_NO_REDUNDANT`, `ISL_BASIC_MAP_NO_IMPLICIT`, `ISL_BASIC_MAP_SORTED`, `ISL_BASIC_MAP_ALL_EQUALITIES`, `ISL_BASIC_MAP_NORMALIZED_DIVS`, and `ISL_BASIC_MAP_REDUCED_COEFFICIENTS` when constraints or dimensions change.
- Map operations clear `ISL_MAP_NORMALIZED` after structural changes and clear `ISL_MAP_DISJOINT` when operations may introduce overlapping disjuncts.
- Empty basic maps are canonicalized by `isl_basic_map_set_to_empty` to a single contradictory equality and no divs/inequalities.
- Rational status is stored in `ISL_BASIC_MAP_RATIONAL` on each basic map; mixed rational/integer disjuncts are rejected by `isl_map_is_rational`.

The code directly rewrites coefficient arrays in place. Dimension insert/move/drop functions maintain consistency between spaces and coefficient columns through `isl_dim_map`, `constraint_drop_vars`, `swap_vars`, and div-row remapping. Some helpers explicitly leave objects temporarily inconsistent, with comments assigning the responsibility for later space updates to the caller.

The map cache state is only two cached simple hull pointers in this chunk. `isl_map_cow` clears them on single-reference maps before mutation, and `isl_map_free` clears them before releasing the object.

## Dependencies

Direct includes and templates in this chunk pull in most of isl's internal infrastructure:

- Core object definitions: `isl_ctx_private.h`, `isl_map_private.h`, `isl_space_private.h`, `isl_local_space_private.h`, `isl_id_private.h`.
- Arithmetic and storage: `isl_blk.h`, `isl_seq.h`, `isl_mat_private.h`, `isl_vec_private.h`, `isl_val_private.h`.
- Constraint and affine machinery: `isl/constraint.h`, `isl_aff_private.h`, `isl_maybe_aff.h`, `isl_lp_private.h`, `isl_equalities.h`, `isl_sample.h`, `isl_tab.h`, `isl_morph.h`.
- Map/set public APIs: `isl/set.h`, `isl/map.h`, `isl/vec.h`.
- Utilities: `isl_reordering.h`, `isl_dim_map.h`, `isl_sort.h`, `isl_options_private.h`, `isl_printer_private.h`.
- Local generated or included implementation templates: `bset_to_bmap.c`, `bset_from_bmap.c`, `set_to_map.c`, `set_from_map.c`, `has_single_reference_templ.c`, `isl_check_named_params_templ.c`, `isl_align_params_bin_templ.c`, `isl_align_params_templ.c`, `check_type_range_templ.c`, `isl_project_out_all_params_templ.c`, `isl_project_out_param_templ.c`, `isl_map_bound_templ.c`, `isl_map_lexopt_templ.c`, `isl_copy_tuple_id_templ.c`, `isl_type_has_equal_space_bin_templ.c`, and `isl_type_check_equal_space_templ.c`.

Many called functions are implemented elsewhere in isl and are required for semantics:

- Simplification/finalization: `isl_basic_map_finalize`, `isl_basic_map_simplify`, `isl_basic_map_gauss`, `isl_basic_map_drop_redundant_divs`, `isl_basic_map_implicit_equalities`, `isl_basic_map_sort_constraints`, and `isl_basic_map_sort_divs`.
- Space manipulation: `isl_space_*` APIs for tuple identity, wrapping, products, domain/range extraction, dimensional moves, resets, and parameter conversion.
- Higher-level composition: `isl_map_intersect`, `map_intersect`, `isl_map_make_disjoint`, `isl_map_plain_is_equal`, `isl_map_plain_is_universe`, `isl_map_is_subset`, and product APIs that appear as calls before their definitions or beyond this range.
- Lexopt/PIP support: `basic_map_partial_lexopt`, `basic_map_partial_lexopt_pw_multi_aff`, `isl_basic_map_lexopt`, `isl_basic_map_lexopt_pw_multi_aff`, and affine/pw-aff conversion routines.

## Risks And Invariants

- Column layout is a hard invariant. Every constraint and div row assumes constant, parameter, input, output/set, and div columns in the exact offsets computed by `pos`, `isl_basic_map_var_offset`, and `isl_basic_map_offset`.
- Space and coefficient arrays must change together. Helpers such as `insert_div_rows` and `move_last` deliberately create temporary mismatches; callers must restore the corresponding space before exposing/finalizing the object.
- Reference counts and final flags control mutation safety. Mutating a shared object without COW would corrupt other owners; duplicating non-final basic maps finalizes them before sharing.
- Error unwinding is manual and ownership-sensitive. Many functions take ownership of multiple objects and use `goto error`; missing a free would leak, while freeing a borrowed object would be unsafe.
- Flag maintenance is semantically significant. Failing to clear sorted/redundant/implicit/normalized flags after row rewrites could make later simplification or equality checks trust stale invariants.
- Empty and universe fast paths rely on "plain" predicates that do not always perform full semantic reasoning. Callers must distinguish obvious-state checks from expensive exact checks.
- Div knownness is recursive. A div with a nonzero denominator can still be semantically unknown if its expression depends on an unknown div.
- The modulo substitution path depends on sorted constraints and paired-constraint adjacency assumptions. Any change to constraint sorting/comparison can affect detection.
- Lexopt over multiple disjuncts relies on unioning piecewise multi-affine results to avoid disjunct blowup. Reverting to map-only union logic could regress performance sharply.
- Several public wrappers return set pointers through map functions because the C structs are layout-compatible. This is intentional but fragile for future type-structure changes.
- The chunk boundary cuts through `isl_basic_set_check_equal_space`; its complete behavior cannot be confirmed from this slice alone.

## Unresolved Cross-Chunk References

- The file continues after line 9846. The visible range ends inside `isl_basic_set_check_equal_space`, after the first argument to `isl_basic_map_check_equal_space`; the second argument and return statement completion are outside the assigned chunk.
- Exact semantic equality and universe predicates for maps/basic maps continue beyond this range, including `isl_map_is_equal`, plain/universe checks, normalization, ordering of divs, and duplicate removal.
- Many operations in this chunk call functions defined later in the same source file, outside this chunk, such as later exact subset/equality helpers, normalization helpers, product/factor APIs, and intersection helpers.
- Template expansions hide concrete function bodies. The report identifies included templates, but the generated functions' full bodies are not visible in `isl_map.c` without expanding the included template files.
- Several core algorithms are delegated to other isl files: Gaussian elimination, redundancy removal, Fourier-Motzkin elimination, tabulation, lexopt/PIP, affine construction, space products, and morph/compression utilities.
- The included conversion files establish the exact cast/wrapper details for set-map aliases, but their full contents are outside this source path's line range.


### chunk_9a751ac8934b_0002 lines 9847-16004

# Chunk Research: chunk_9a751ac8934b_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_map.c`
Line range: 9847-16004

## Scope

This chunk is the final large segment of `isl_map.c`. It starts in the equality/space-checking area after `isl_basic_set_check_equal_space`, includes generated type-template inclusions for map space checks, and then implements a broad set of map/basic-map/set operations: equality and subset predicates, universe and emptiness tests, div ordering/alignment, fixed-value detection, normalization and hashing, product/factor transformations, wrapping/flattening/parameter realignment, binding and unbinding parameters, matrix extraction/construction, nested-space zip/curry/uncurry, order/equality constraints, multi-affine and piecewise preimage substitution, output div/mod expression recovery, div-expression comparison, outward tightening, and final linear dimension transforms.

The range ends exactly at the end of file with `isl_basic_set_transform_dims`, so there are no trailing source lines outside this chunk for this file.

## APIs And Entry Points

- Space/equality wrappers: `isl_set_has_equal_space`, `isl_set_basic_set_check_equal_space`, `isl_map_is_equal`, `isl_basic_map_is_strict_subset`, `isl_map_is_strict_subset`, `isl_set_is_strict_subset`.
- Universe/emptiness APIs: `isl_basic_map_plain_is_universe`, `isl_basic_map_is_universe`, set wrappers, `isl_map_plain_is_universe`, `isl_basic_map_is_empty`, `isl_basic_map_plain_is_empty`, `isl_basic_map_plain_is_non_empty`, `isl_basic_set_is_empty`, `isl_map_remove_empty_parts`.
- Div-local-variable APIs: `isl_basic_map_order_divs`, `isl_map_order_divs`, `isl_basic_set_sort_divs`, `isl_basic_map_expand_divs`, `isl_basic_map_align_divs`, `isl_map_align_divs_internal`, `isl_map_align_divs`, `isl_set_align_divs`, and list-alignment helpers.
- Set/map relation predicates: `isl_basic_set_compare_at`, `isl_basic_set_follows_at`, `isl_set_follows_at`, fixed-dimension predicates and value extraction, boundedness checks, sign checks, single-valued/injective/bijective/identity/translation/box/wrapping predicates.
- Normalization and representation APIs: `isl_basic_map_sort_constraints`, `isl_basic_map_normalize`, `isl_map_remove_obvious_duplicates`, `isl_map_normalize`, plain comparison/equality, list extraction, list intersection/union, hash functions, counts, foreach/every callbacks, lift and size helpers.
- Product/factor APIs: basic/map product, flat product, domain/range product, flat domain/range product, set product, and factor functions that project wrapped product components back out.
- Space transformation APIs: wrap/unwrap, reset, flatten, realign, parameter alignment, drop unused params via included templates, bind/unbind params, insert domain, zip/curry/range-curry/uncurry checks and transforms.
- Constraint and matrix APIs: equality/opposition/order constraints, equalities/inequalities matrix extraction, construction from constraint matrices, div retrieval, substitution, output upper-bound extraction, div-expression comparison, div constant mutation, outward tightening, and dimension matrix transforms.
- Preimage APIs: `isl_basic_map_preimage_multi_aff`, basic set/domain/range wrappers, map/set `multi_aff` preimages, piecewise multi-affine preimages, and `multi_pw_aff` preimages.
- Output expression recovery APIs: `isl_basic_map_output_defining_equality`, `isl_basic_map_find_output_upper_div_constraint`, `isl_basic_map_try_find_output_mod`, `isl_basic_map_try_find_output_div_mod`, and `isl_basic_map_try_find_any_output_div_mod`.

Most `isl_set` and `isl_basic_set` functions are thin wrappers over map/basic-map implementations using `set_to_map`, `bset_to_bmap`, `set_from_map`, and `bset_from_bmap`.

## Control Flow

Equality checking first tries cheap normalized/plain equality and falls back to aligned-parameter subset checks in both directions. Strict subset checks similarly test one subset relation and negate the reverse subset result.

Universe detection is layered. A basic map with no equality or inequality constraints is plainly universe. Otherwise, if it has no local variables, it is not universe. If all constraints involve divs, it constructs an explicit universe in the same space and checks whether that universe is a subset of the candidate.

Emptiness relies on flags and cached samples before expensive sampling. Rational basic maps are copied and redundancy-reduced, while integral maps invalidate the cached sample, convert through an underlying set, call `isl_basic_set_sample_vec`, store the new sample, and set the empty flag when the sample has size zero.

Div ordering and alignment build a dependency order among local variables. `isl_basic_map_order_divs` swaps later dependencies earlier and rejects self-dependent divs. Alignment copies missing known div definitions from a source basic map, adds div constraints for copied divs, inserts unknown unconstrained divs when needed, swaps into the source order, and reorders remaining divs. Map-level alignment computes divs, orders them, aligns the first basic map against the rest, then aligns all other basic maps back to the first.

Normalization sorts inequality constraints by last nonzero variable and coefficient shape, removes redundant constraints, sorts basic maps, and deletes exact duplicate basic maps. Plain equality copies and normalizes both inputs, then compares spaces and all normalized parts.

Product operations construct new spaces and `isl_dim_map` mappings, copy constraints from each operand into a combined result, simplify, and finalize. Map-level products iterate the Cartesian product of basic-map parts and optionally remove obvious duplicates for domain/range products.

Factor operations require wrapped domain/range product spaces, compute the result space with an `isl_space_factor_*` helper, project out unwanted dimensions, and reset the map space.

Realignment and parameter alignment build reorderings and dimension maps, then reallocate each basic map in the new space, copy constraints through the map, run Gaussian elimination, finalize, and clear normalized/sorted flags as needed.

Preimage substitution is the most complex flow. Basic-map preimage aligns divs in the `isl_multi_aff`, verifies the transformed range matches the selected domain/range of the basic map, allocates a result with enough local variables for `ma` divs, original divs, and possible stride divs, copies `ma` div definitions, rewrites every equality/inequality/div through `isl_seq_preimage`, adds stride constraints for non-rational maps when affine components have denominators, simplifies, and finalizes. Map-level preimage aligns parameters if necessary, applies the basic-map operation to each part, resets the map space, and clears disjoint/normalized flags. Piecewise variants union the preimage of each piece after intersecting with the piece domain/range; empty piecewise maps produce an empty map in the substituted space.

Output div/mod recovery scans sorted constraints for recognizable patterns. It first detects defining equalities for outputs, including modulo cases involving one output-dependent div and paired bounds. Later routines search inequality pairs that define `x = floor((e + c) / m)` or modulo expressions, construct `isl_aff` expressions on wrapped spaces, prune unusable unknown divs, then unwrap/project the expression back to input-parameter space.

## State And Data Effects

- Functions follow ISL ownership conventions: `__isl_take` inputs are consumed and freed on error, `__isl_keep` inputs are borrowed, and `__isl_give` returns transfer ownership.
- Many mutating operations use copy-on-write (`isl_basic_map_cow`, `isl_map_cow`, `isl_basic_set_cow`) before changing arrays or spaces.
- Basic-map mutable state includes `dim`, `n_eq`, `n_ineq`, `n_div`, `eq`, `ineq`, `div`, `sample`, `extra`, and flag bits such as `EMPTY`, `RATIONAL`, `SORTED`, `FINAL`, `NORMALIZED_DIVS`, and `REDUCED_COEFFICIENTS`.
- Map mutable state includes `dim`, basic-map array `p`, part count `n`, and flags such as `NORMALIZED` and `DISJOINT`.
- Cache-sensitive operations explicitly clear or invalidate flags after transformations. Examples include unmarking normalized maps after div alignment/realignment, clearing sorted/normalized-div/reduced-coefficient flags after dimension transforms, and clearing disjoint/normalized state after multi-aff preimage.
- Space-changing operations transfer or replace `isl_space` objects using take/restore/reset helpers and must keep each basic part's space consistent with the parent map/set space.
- Preimage operations introduce new local variables and constraints, especially stride variables for non-rational maps with affine denominators.
- `is_internal` uses `ctx->normalize_gcd` as a temporary `isl_int` accumulator for inner products, which is shared context scratch state.

## Dependencies

- Relies on earlier same-file helpers outside this chunk for allocation, copy/free, offsets, range checks, adding/dropping constraints/divs, intersect/union/apply/reverse/project/reset-space, wrappers between set/map and basic-set/basic-map, parameter alignment binary helpers, and `isl_map_transform`.
- Uses generated template inclusions: `isl_type_has_equal_space_bin_templ.c`, `isl_type_check_equal_space_templ.c`, `isl_type_has_space_templ.c`, and `isl_drop_unused_params_templ.c`.
- Depends on ISL core types and helpers from other files: `isl_space`, `isl_reordering`, `isl_dim_map`, `isl_mat`, `isl_vec`, `isl_val`, `isl_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_constraint`, `isl_local_space`, `isl_basic_map_list`, `isl_basic_set_list`, and `isl_set_list`.
- Uses sequence/integer utilities such as `isl_seq_*`, `isl_int_*`, `isl_hash_*`, `isl_sort`, `qsort`, and `isl_die`.
- Uses solver/tableau functionality in `isl_basic_map_solve_lp`, `isl_tab_from_basic_set`, `isl_tab_add_ineq`, `isl_tab_snap`, and `isl_tab_rollback`.
- Uses simplification/finalization algorithms from elsewhere: `isl_basic_map_remove_redundancies`, `isl_basic_map_simplify`, `isl_basic_map_gauss`, `isl_basic_map_finalize`, and `isl_basic_set_finalize`.
- Output div/mod recovery depends on earlier chunk helpers including `extract_bound_from_constraint`, `find_earlier_constraint_in_pair`, `find_later_constraint_in_pair`, `div_involves_vars`, `extract_aff`, and lower-bound extraction helpers.

## Risks And Invariants

- Div ordering assumes known div definitions form an acyclic dependency graph; self-dependency triggers an internal error, while more complex cycles rely on swap/retry behavior and later finalization.
- Div alignment intentionally leaves redundant divs and unfinalized state; callers must not assume the result has been simplified or normalized.
- Many functions use `int` loop indexes against `isl_size` counts. Negative `isl_size` errors are usually checked before loops, but truncation would be a risk for pathologically huge objects.
- `isl_basic_map_is_empty` mutates the borrowed `bmap` by clearing/storing `sample` and setting `EMPTY`, even though the API takes `__isl_keep`; callers must tolerate cache mutation.
- `isl_map_plain_is_universe` returns true if any basic map is plainly universe, which is correct for a union representation but easy to misread as an all-parts check.
- Hash functions normalize copies and return `0` on allocation/dimension failure, so `0` is both a possible hash value and an error sentinel.
- Product and preimage allocation sizes are derived from operand part counts, div counts, and stride counts; large inputs can expand quadratically for map products or linearly per piece for piecewise preimage.
- Parameter alignment requires named parameters when spaces are not already aligned. Unnamed unaligned parameters are rejected.
- Space transforms like wrap/unwrap/flatten/curry/zip mostly change interpretation and dimensions, not constraint coefficients, except `zip` swaps variable blocks. The space and coefficient order must remain exactly synchronized.
- Matrix extraction/construction uses caller-specified dimension-type order. Passing a different order changes column interpretation without additional semantic validation.
- `isl_basic_map_from_constraint_matrices` treats extra matrix columns beyond `1 + dim` as unknown local variables by allocating divs with zero denominators.
- Output div/mod recognizers depend on sorted constraints and exact syntactic coefficient patterns. Semantically equivalent but differently represented constraints may not be recognized.
- `isl_basic_map_set_div_expr_constant_num_si_inplace` is deliberately in-place and trusts the caller that changing a div constant numerator preserves meaning; misuse can silently corrupt representation semantics.
- `isl_basic_set_tighten_outward` changes inequality constants based on a supplied interior point. If the point is not actually interior to the intended superset, disjointification/tightening may exclude valid points.
- `isl_basic_map_transform_dims` requires a square matrix whose row count fits the selected dimension range and clears normalization-related flags after coefficient transformation.

## Unresolved Cross-Chunk References

- The chunk starts after a function body from the previous range; the exact preceding `isl_basic_set_check_equal_space` wrapper context is outside this chunk.
- Core representation definitions for `isl_basic_map`, `isl_map`, flags, and ownership macros are in headers and earlier source, not in this chunk.
- Allocation, simplification, finalization, intersection/union, projection, and apply-range implementations are outside this range, so this chunk's higher-level behavior depends on those algorithms.
- Several helpers used by output div/mod recovery are defined earlier in `isl_map.c`; their exact edge cases must be read in prior chunks to fully validate pattern detection.
- Preimage coefficient rewriting is delegated to `isl_seq_preimage`; this chunk documents how it is called but not the arithmetic implementation.
- Template-generated functions included in this range expand from external template files; their exact generated bodies are not visible in this source slice.

