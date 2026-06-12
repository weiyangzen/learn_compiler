# Research: sources/llvm-project/polly/lib/External/isl/isl_tab_pip.c

## Purpose

`isl_tab_pip.c` implements parametric integer programming and lexicographic optimization on top of isl tableaus. It computes lexicographic minima or maxima of basic maps over parameter domains, tracks pieces of the domain with no solution, and exposes helper APIs for non-trivial lexicographic search and incremental tableau lexmin wrappers.

The file's central idea is to start from a lexicographically smaller sample point using a "big parameter" `M`, then pivot or split the parameter context until a feasible lexicographically optimal sample is found. Integer feasibility is handled by regular cuts, parametric cuts, and context splits.

## Important APIs/Data Structures

- `struct isl_context_op` defines the polymorphic context interface. Implementations provide operations for adding constraints, testing inequality signs, inserting divs, snapshot/restore, detecting equalities, choosing split rows, and freeing context state.
- `struct isl_context` stores the operation table and `n_unknown`, the number of final unknown integer divisions in the input domain.
- `struct isl_context_lex` stores a context as an isl tableau. It supports lexicographic context reasoning.
- `struct isl_context_gbr` stores a context using a basic set plus generalized basis reduction state and samples.
- `struct isl_sol` is the solver accumulator. It stores optimization mode (`max`, `rational`), result space, active context, partial solution stack, and callbacks for adding solution or empty-domain pieces.
- `struct isl_sol_map` accumulates results as an `isl_map` plus optional empty `isl_set`.
- `struct isl_sol_pma` accumulates results as an `isl_pw_multi_aff` plus optional empty `isl_set`.
- `struct isl_partial_sol` stores a domain piece and optional affine solution while recursive context splits unwind.
- `isl_tab_lexmin` is a small public wrapper around a tableau for rational or integer lexmin in non-negative sets.
- Public/internal entry points in this file include:
  - `isl_tab_basic_set_non_trivial_lexmin`
  - `isl_tab_lexmin_free`
  - `isl_tab_lexmin_from_basic_set`
  - `isl_tab_lexmin_dim`
  - `isl_tab_lexmin_add_eq`
  - `isl_tab_lexmin_cut_to_integer`
  - `isl_tab_lexmin_get_solution`
  - template-generated lexopt entry points from `isl_tab_lexopt_templ.c` for `isl_map` and `isl_pw_multi_aff` variants.

## Control Flow

The main partial lexopt path is:

1. `basic_map_partial_lexopt_base_sol` prepares the problem by copying/sorting context divs, aligning the input basic map with the context, initializing an `isl_sol`, and building a main tableau with `tab_for_lexmin`.
2. `tab_for_lexmin` creates a tableau for lexicographic min/max, applies equalities and inequalities through `add_lexmin_valid_eq` and `add_lexmin_ineq`, and restores the lexicographic invariant with `restore_lexmin`.
3. `find_solutions_main` transfers purely parametric equalities from the main tableau into the context, records no-solution pieces for strict complements, snapshots the context, and calls `find_solutions`.
4. `find_solutions` repeatedly:
  - restores obvious lexicographic feasibility,
  - asks `row_sign` whether active rows are always non-negative, always need a pivot, or require a context split,
  - recurses through `find_in_pos` for the non-negative side of a split,
  - adds negative-side context constraints and continues pivoting,
  - checks integer feasibility if rational optimization is not enough,
  - adds regular cuts, parametric cuts, or context div/equality splits depending on which row coefficients are integral.
5. When a feasible or empty piece is reached, `sol_add` converts the tableau sample into an affine matrix over the context domain and pushes a partial solution.
6. As recursion levels unwind, `sol_pop`, `combine_initial_if_equal`, and `sol_dec_level` merge adjacent compatible partial solutions or emit them through `sol_map`/`sol_pma` callbacks.

The non-trivial lexmin path in `isl_tab_basic_set_non_trivial_lexmin` is a branch-and-bound search:

1. Initialize a tableau and region data.
2. Cut to an integer lexicographic sample.
3. Detect the first trivial region.
4. Branch over positive/negative cases for region directions.
5. Record the best solution and add constraints forcing subsequent solutions to be better in the first `n_op` coordinates.

## Dependencies

- Includes isl internals: `isl_ctx_private.h`, `isl_map_private.h`, `isl_tab.h`, `isl_sample.h`, `isl_mat_private.h`, `isl_vec_private.h`, `isl_aff_private.h`, `isl_constraint_private.h`, `isl_options_private.h`, and `isl_config.h`.
- Uses sequence arithmetic from `<isl_seq.h>` and multiprecision integer helpers through isl's `isl_int` API.
- Includes implementation files/templates directly:
  - `<bset_to_bmap.c>` to treat basic sets as basic maps in helper checks.
  - `"isl_tab_lexopt_templ.c"` twice, once for `isl_map` and once for `isl_pw_multi_aff`.
- Relies heavily on tableau primitives such as allocation, pivoting, adding rows, marking empty/redundant, snapshots, rollbacks, basis push/pop, sample storage, and div insertion.
- Uses context option `dom->ctx->opt->context` to choose lexicographic context or GBR context.

## Integration Points

- Provides the lexicographic optimization engine used by isl map/set operations generated from `isl_tab_lexopt_templ.c`.
- Interacts with `isl_basic_map`, `isl_basic_set`, `isl_map`, `isl_set`, `isl_multi_aff`, `isl_pw_multi_aff`, and `isl_pw_aff` to convert tableau samples into user-visible affine/piecewise results.
- Context implementations integrate with the same solver through `isl_context_op`, allowing the main search to be independent of whether context reasoning uses a lex tableau or GBR.
- Integer division alignment functions (`copy_divs`, `align_context_divs`, `context_*_insert_div`) keep newly introduced cuts consistent between the main tableau and context domain.
- Conflict reporting for non-trivial lexmin is routed through `tab->conflict` callbacks when infeasibility identifies contributing constraints.

## Risks

- The solver mutates tableaus, basic maps, constraints, and sometimes temporarily negates input coefficient rows before restoring them. Any missed restoration would corrupt caller-owned data.
- Control flow is deeply stateful: snapshots, callbacks, row-sign caches, partial solution levels, and context rollback all have to stay synchronized.
- The "big parameter" representation is subtle. Incorrect handling of `M` coefficients can produce false boundedness, false unboundedness, or wrong affine output signs for maximization.
- Integer cut logic depends on correctly classifying constant, parameter, and variable coefficient integrality. Misclassification can incorrectly mark a problem empty or miss a required split.
- Context div insertion must preserve ordering before unknown divs. Violating this can let generated divs depend on unknown divs or break affine result construction.
- `find_solutions` recursion and non-trivial branch-and-bound can blow up on problems that require many parameter splits or region cases.
- The file includes C implementation/template files directly, so macro environment and include order matter for builds.

## Test/Build Signals

- Build signals:
  - Must compile with isl private headers and template include paths available.
  - Warnings around unused debug helper `check_lexpos` are intentionally suppressed with an `unused` attribute.
  - Template inclusion should generate both map and piecewise multi-affine lexopt variants without macro leakage.
- Behavioral tests should cover:
  - rational and integer lexicographic minimum,
  - maximization path using `M - x`,
  - empty-domain tracking through the optional `empty` set,
  - context split cases where a row can be positive or negative depending on parameters,
  - parametric cuts that introduce new divs,
  - unknown divs in the initial context,
  - merging adjacent equal partial solutions,
  - `isl_tab_lexmin_add_eq` and `isl_tab_lexmin_cut_to_integer`,
  - non-trivial lexmin with conflict callbacks.
- Regression signals should include comparisons against known isl string results for piecewise affine outputs, not only feasibility, because many bugs here preserve existence while changing domains or affine formulas.
