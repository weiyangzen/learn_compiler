# Research: sources/llvm-project/polly/lib/External/isl/isl_tab_lexopt_templ.c

## Purpose

`isl_tab_lexopt_templ.c` is a macro template for computing partial lexicographic optima over an `isl_basic_map`. It is parameterized by `TYPE` and `SUFFIX`, producing variants that return either map-like or piecewise multi-affine results. The template performs preprocessing around the core tableau/PIP lexopt algorithm: domain intersection, output div/mod substitution, implicit equality and redundancy cleanup, and symmetry reduction for parallel constraints.

## Important APIs And Data Structures

- `SF(isl_tab_basic_map_partial_lexopt,SUFFIX)` is the generated external entry point. It accepts a basic map, a domain basic set, an optional `empty` output set, and optimization flags.
- `SF(basic_map_partial_lexopt_intersected,SUFFIX)` performs recursive preprocessing after the domain has been incorporated into the basic map.
- `SF(basic_map_partial_lexopt,SUFFIX)` chooses between the base solver and symmetry handling based on `ctx->opt->pip_symmetry` and `parallel_constraints`.
- `SF(basic_map_partial_lexopt_symm,SUFFIX)` rewrites a set of parallel constraints into one constraint using a new input dimension representing the minimum of their input-side constants.
- `SF(basic_map_partial_lexopt_plugin,SUFFIX)` handles discovered output floor/mod expressions by moving an output dimension into the input/domain context, recursively solving a smaller problem, and pulling the result back.
- The template uses helper hooks that are expected to exist in the including translation unit: `basic_map_partial_lexopt_base`, `basic_map_partial_lexopt_symm_core`, `parallel_constraints`, `all_single_occurrence`, `extract_domain`, and `FN(TYPE,pullback_multi_aff)`.

## Control Flow

The generated entry point first intersects `bmap` with `dom` unless `ISL_OPT_FULL` is set. It then calls the intersected recursive routine.

The intersected routine first asks `isl_basic_map_try_find_any_output_div_mod` whether an output dimension is forced to a floor or modulo expression. If so, `basic_map_partial_lexopt_plugin` creates a domain extension for the affine expression, applies it to both `bmap` and `dom`, equates the moved input dimension to the output dimension, recurses, preimages the empty set if present, and pulls back the result.

If no plug-in expression is found, `empty` is initialized to `NULL`. For full optimization, the domain is extracted from the basic map. If the domain has no dimensions, the code skips equality and redundancy preprocessing and proceeds directly to lexopt recursion. Otherwise, it runs `isl_basic_map_detect_equalities` and `isl_basic_map_remove_redundancies` before continuing.

The recursive lexopt routine checks `ctx->opt->pip_symmetry`. If symmetry is disabled or no eligible parallel constraints are found, it calls the base solver. If parallel constraints are found, the symmetry path collects all compatible parallel inequalities, stores their input-side coefficients in `cst`, drops the originals, adds one new input dimension `u`, adds one replacement inequality to `bmap`, adds constraints `u <= b_i(p)` to `dom`, and calls the symmetry core to solve and plug the minimum definition back into the result.

## Dependencies

The file depends on macro definitions from its includer: `TYPE`, `SUFFIX`, `FN`, and the base/symmetry helper functions. It also uses `isl_basic_map`, `isl_basic_set`, `isl_set`, `isl_aff`, `isl_multi_aff`, `isl_mat`, `isl_vec`, `isl_space`, `isl_ctx`, and sequence/integer helpers.

Optimization behavior depends on flags declared in `isl_tab.h`: `ISL_OPT_MAX` and `ISL_OPT_FULL` are used directly here, while other flags may be forwarded to helper implementations.

## Integration Points

This template sits between the public `isl_tab_basic_map_partial_lexopt*` declarations and the lower-level lexopt solvers provided by the including source file. It does not itself build a tableau, but it prepares the basic map and domain so the base solver can use the tableau/PIP machinery more effectively.

The symmetry reduction is tied to the PIP option `ctx->opt->pip_symmetry`. It relies on `parallel_constraints` and `all_single_occurrence` to avoid rewriting constraints whose input variables also appear in other inequalities. The plugin path integrates with affine pullback APIs so the result is expressed in the original space after recursive dimensionality reduction.

## Risks

Template inclusion makes API names and ownership discipline dependent on macro context. Missing or mismatched helper definitions will produce compile-time failures that may be hard to trace back to this template.

The symmetry transformation changes both `bmap` and `dom` dimensions. Incorrect dimension accounting for parameters, input dimensions, output dimensions, or divs would produce malformed constraints or results in the wrong space.

Ownership is dense in the error paths. The code transfers and frees `bmap`, `dom`, `aff`, `ma`, `insert`, `cst`, `var`, `list`, `map_space`, and `set_space` across recursive calls. A small change can introduce leaks or double frees.

The optimization logic assumes that all domain information is available in `bmap` before preprocessing. Skipping the initial intersection except for `ISL_OPT_FULL` is therefore part of the semantic contract.

## Test And Build Signals

Build signals should include both generated instantiations of the template, especially the map and piecewise multi-aff variants declared from `isl_tab.h`. Compile errors in macro expansion are the primary immediate signal.

Behavioral coverage should include lexicographic minima and maxima, full and partial optimization, domains with and without dimensions, empty-domain reporting, output div/mod plugin cases, and PIP symmetry enabled versus disabled. Regression tests should verify that rewritten parallel-constraint cases produce the same optimum as unreduced cases and that results are pulled back to the original domain and map spaces.
