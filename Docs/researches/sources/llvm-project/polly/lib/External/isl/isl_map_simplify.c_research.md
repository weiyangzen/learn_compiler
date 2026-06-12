# Research: sources/llvm-project/polly/lib/External/isl/isl_map_simplify.c

## Purpose

`isl_map_simplify.c` implements most internal simplification, gist, disjointness, div cleanup, variable elimination, and coefficient-reduction logic for isl basic maps, maps, basic sets, and sets. It works directly on the private `isl_basic_map` representation: equality rows, inequality rows, local integer divisions, flags, and spaces.

The file is both a normalization engine and a context-aware simplifier. It can simplify a single basic map, remove information implied by a context, test disjointness, remove redundant divs, and reduce coefficients exposed by equality constraints.

## Important APIs and Data Structures

- Constraint normalization APIs: `isl_basic_map_normalize_constraints()` and `isl_basic_set_normalize_constraints()` remove common factors, drop tautologies, and detect contradictions.
- Gaussian elimination APIs: `isl_basic_map_gauss5()`, `isl_basic_map_gauss()`, and `isl_basic_set_gauss()` row-reduce equalities and eliminate variables from constraints.
- Core simplification APIs: `isl_basic_map_simplify()` and `isl_basic_set_simplify()` repeatedly normalize constraints/divs, remove duplicate divs, eliminate unit/integral divs, eliminate divs from equalities/inequalities, gauss, normalize divs, and remove duplicate/opposite constraints.
- Elimination APIs: `isl_basic_map_eliminate_vars()`, `isl_basic_map_eliminate()`, and set wrappers use equality elimination, Fourier-Motzkin, or project/restore behavior depending on rational/integer status.
- Gist APIs: `isl_basic_map_gist()`, `isl_map_gist_basic_map()`, `isl_basic_map_plain_gist()`, `isl_map_plain_gist_basic_map()`, `isl_map_gist()`, and domain/range/params wrappers remove constraints redundant in a context.
- Disjointness APIs: `isl_basic_map_plain_is_disjoint()`, `isl_map_plain_is_disjoint()`, `isl_map_is_disjoint()`, `isl_basic_map_is_disjoint()`, and set wrappers combine quick checks with full intersection when needed.
- Div-related helpers include duplicate-div removal, explicit div extraction from equalities or bounds, unit-div elimination, redundant-div removal, div coalescing, unknown-div constraint dropping, and `isl_basic_map_shift_div()`.
- Internal helper structures include `isl_constraint_index` for inequality hashing, `test_ineq_data` for redundant-div tests using tableaux, and `isl_reduce_coefficients_data` for coefficient reduction through variable compression.

## Control Flow

The main `isl_basic_map_simplify()` loop continues while progress is made. Each pass checks for obvious emptiness, normalizes equality and inequality rows, reduces and normalizes known div expressions, removes duplicate divs, eliminates divs with unit coefficients, eliminates divs through equality and inequality reasoning, removes integral divs, runs Gaussian elimination, normalizes divs appearing in equalities, and exploits duplicate or opposite inequalities. Opposite inequalities can reveal contradictions, equalities, residue simplifications, or better div definitions.

Gaussian elimination works from the last variable backward. It swaps equality rows into pivot position, normalizes sign, eliminates the pivot from other equalities, inequalities, and compatible div expressions, and drops zero equalities or detects inconsistent constants.

Gist computation converts maps to underlying sets when useful, removes irrelevant context constraints, computes affine hull intersections, optionally compresses variables, uses tableaux to identify redundant inequalities, then reconstructs overlying maps and reintroduces meaningful div constraints. Plain gist is simpler: it aligns divs with a known-div context, sorts constraints, and drops exact matching equalities and inequalities.

Disjointness proceeds from cheap global checks to pairwise basic-map checks. Plain basic-map disjointness reduces constraints through the equalities of the other basic map looking for constant contradictions; full basic-map disjointness falls back to intersection and emptiness testing.

## Dependencies

The file includes `isl_ctx_private.h`, `isl_map_private.h`, equality helpers, public map APIs, sequence helpers, tableau support, private space/matrix/vector headers, and conversion templates for set/map and basic-set/basic-map reuse. It depends on low-level `isl_seq_*` arithmetic, `isl_tab` redundancy and LP routines, `isl_mat` compression/preimage operations, and the flag/field layout declared in `isl_map_private.h`.

## Integration Points

This is a central implementation dependency for map/set normalization, projection, subtraction, coalescing, subset/disjointness checks, and context simplification. `isl_map_subtract.c` calls simplification/finalization on difference pieces and uses disjointness/subset helpers declared or implemented here. The private header exposes many of this file's functions to the rest of isl.

The file also integrates with the template conversion helpers `bset_to_bmap.c`, `bset_from_bmap.c`, `set_to_map.c`, and `set_from_map.c`, letting one implementation serve both map and set APIs.

## Risks

Many helpers mutate raw constraint rows and temporarily alter constants or signs while testing properties. Any missed restoration can corrupt constraints. Flag maintenance is critical: modifying inequalities must clear sorted, reduced-coefficient, no-redundant, and no-implicit flags as appropriate.

Div handling is especially sensitive. Unknown divs, nested divs, div ordering, and circular definitions are guarded in many places; relaxing those checks can produce unsound simplifications. Fourier-Motzkin elimination can introduce many constraints, so redundancy cleanup and early emptiness detection are important for performance.

Some coefficient-reduction behavior explicitly leaves maps in an internally inconsistent but expected state for downstream coalescing behavior. This creates risk for callers that assume every simplified basic map is fully gaussed or canonical.

## Test and Build Signals

Build signals include successful compilation with private matrix/vector/tableau APIs and all set/map conversion templates. Test signals include simplification of maps with duplicate/opposite inequalities, empty and universe inputs, rational and integer projections, known and unknown divs, residue-based simplifications, gist with empty/universe/multi-disjunct contexts, disjointness across equal/different spaces and parameters, and coefficient reduction under equality constraints.

Runtime validation should include isl test cases that exercise `isl_basic_map_simplify()`, `isl_basic_map_finalize()`, `isl_map_gist*()`, `isl_map_is_disjoint()`, `isl_basic_map_drop_redundant_divs()`, and projection/elimination APIs, preferably under assertions and memory sanitizers.
