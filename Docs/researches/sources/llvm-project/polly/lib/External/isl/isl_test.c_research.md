# Research: sources/llvm-project/polly/lib/External/isl/isl_test.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d18729db9d21_0001: lines 1-8428
- chunk_f2479997fc5f_0002: lines 8429-10797

## Synthesized Findings

### chunk_d18729db9d21_0001 lines 1-8428

# Chunk Research: chunk_d18729db9d21_0001

Source path: `sources/llvm-project/polly/lib/External/isl/isl_test.c`  
Line range: 1-8428

## Scope And Purpose

This chunk contains the opening and main body of `isl_test.c`, a broad C test driver for isl functionality vendored under Polly. It is not library implementation code; it is a dense collection of regression and behavioral tests that exercise parsing, object construction, set/map operations, hulls, coalescing, transitive closure, lexicographic optimization, dependence and flow analysis, schedule construction, affine and piecewise expression algebra, binding/unbinding, product/equality/fixedness, vertices, union operations, loci, and the beginning of evaluation tests.

The file depends on the isl public API plus several private headers, so the tests intentionally inspect internal representation in places, such as `ctx->opt`, `set->n`, `map->n`, and `bset->n_div`. Many tests are built from string descriptions of isl objects and compare the resulting isl objects against expected strings or structural invariants.

Line 8428 is the start of `test_eval_aff`; the function body continues outside this chunk.

## APIs And Test Entry Points

Top-level or externally visible test functions defined in this chunk include:

- `test_parse_map`, `test_parse_map_equal`, `test_parse_pwqp`: simple parse helpers for maps and piecewise quasipolynomials.
- `test_parse`: orchestrates parser tests for maps, affine expressions, multi values, multi piecewise affine expressions, union piecewise multi affine expressions, modulo/floor/min/max syntax, tuple syntax, named parameters, and equivalent textual forms.
- `test_application_case`, `test_application`: read `.omega` test input files and validate applying a basic map to a basic set.
- `test_affine_hull_case`, `test_affine_hull`: validate affine hull behavior from `.polylib` files and targeted div/recession cases.
- `test_coalesce_set`, `test_coalesce_unbounded_wrapping`, `test_coalesce`: validate coalescing semantics and regression cases.
- `test_factorize`: exercises `isl_basic_set_factorizer`.
- `test_one_schedule`, `test_special_schedule`, `test_schedule`, `test_schedule_whole`, `test_schedule_incremental`: validate schedule construction, dependence satisfaction, tilability/parallelism, scheduler options, and algorithm variants.
- `test_plain_injective`, `test_injective`: validate union-map injectivity checks.
- `test_aff`: orchestrates affine, piecewise affine, union piecewise affine, multi piecewise affine, and multi union piecewise affine operations.
- `test_dim_max`, `test_product`, `test_equal`, `test_fixed`, `test_vertices`, `test_union_map`, `test_union_pw`: validate optimization, products, equality/fixedness, vertices, union map/set, and union quasipolynomial operations.

Major static helper/test functions include:

- Parsing/reparse helpers: `test_parse_pwaff`, `test_parse_multi_val`, `test_parse_pma`, `test_parse_upma`, `test_parse_mpa`, `test_parse_mupa`, `test_parse_multi`.
- Generic equality helpers: `val_check_equal`, `map_is_equal`, `map_check_equal`, `set_is_equal`, `set_check_equal`, `uset_is_equal`, `uset_check_equal`.
- Value tests: `test_un_val`, `test_bin_val`, `test_val`.
- Construction and dimension tests: `test_construction_1`, `test_construction_2`, `test_construction`, `test_dim`.
- Integer division/projection tests: `test_elimination`, `test_div`.
- Hull and gist tests: `test_recession_cone`, `test_plain_unshifted_simple_hull_special`, `test_various_simple_hull`, `test_simple_hull`, `test_convex_hull_case`, `test_convex_hull_algo`, `test_convex_hull`, `test_gist_empty_pair`, `test_gist_empty`, `test_plain_gist`, `test_gist`.
- Closure/boolean/lex/min tests: `cocoa_fig_1_right_graph`, `cocoa_fig_1_right_power`, `cocoa_fig_1_right_tc`, `test_closure`, `check_bool`, `test_isl_bool`, `test_lex`, `test_lexmin`, `test_pw_max`, `test_min_special`, `test_min_special2`, `check_single_expr_min`, `test_min_mpa`, `test_min`.
- Dependence/flow tests: `collect_must_may`, `common_space`, `test_dep`, `test_flow`.
- Schedule helpers: `check_injective`, `compute_schedule_with_context`, `compute_schedule`, `test_has_schedule`, `test_padded_schedule`, `test_special_conditional_schedule_constraints`, `test_special_conditional_schedule_constraints_2`, `test_conditional_schedule_constraints`, `test_strongly_satisfying_schedule`, `test_conflicting_context_schedule`, `test_coalescing_schedule`, `test_skewing_schedule`.
- Affine/expression operation suites: `test_upa`, `test_bin_aff`, `test_bin_pw_aff`, `test_upma_test`, `test_bin_upma`, `test_bin_upma_fail`, `test_upma_uset`, `test_un_mpa`, `test_bin_mpa`, `test_un_mupa`, `test_bin_mupa`, `test_mupa_set`, `test_mupa_uset`, `test_mupa_ma`, `test_mupa_pa`, `test_mupa_pma`, `test_mupa_upma`, `test_aff_set_tuple_id`, `test_aff_normalize`.
- Binding/unbinding suites: `test_bind_set`, `test_bind_map_domain`, `test_bind_umap_range`, `test_bind_pma_domain`, `test_bind_pma_domain_wrapped`, `test_bind_aff`, `test_bind_pa`, `test_bind_mupa`, `test_bind`, `test_unbind_set`, `test_unbind_aff`, `test_unbind_multi_aff`, `test_unbind`.
- Locus/evaluation start: `test_locus`, `test_eval_1`, `test_eval_2`, `test_eval_3`, and the declaration/header of `test_eval_aff`.

Several template includes generate additional typed helpers:

- `check_reparse_templ.c`, `check_reparse_test_templ.c`, and `check_parse_fail_test_templ.c` generate parsing/reparse helpers for selected `BASE` types.
- `isl_test_plain_equal_templ.c` generates `*_check_plain_equal` helpers for `multi_val`, `multi_aff`, `aff`, `pw_multi_aff`, `union_pw_aff`, and `union_pw_qpolynomial`.
- `isl_test_list_templ.c` generates list conversion tests for combinations of basic maps, basic sets, sets, maps, union sets, and union maps.

## Control Flow

The chunk is organized as many small test drivers, each returning `0`/`-1` or `isl_stat_ok`/`isl_stat_error`. The common control-flow pattern is:

1. Parse or construct one or more isl objects from string literals, input files, or low-level constructors.
2. Run the isl operation being tested.
3. Compare the output to an expected object, value, boolean, or structural property.
4. Free owned isl objects.
5. Return an error or call `isl_die` on mismatch.

The tests are mostly independent, but larger orchestrators call a sequence of smaller helpers:

- `test_parse` calls multi-expression parsing tests before map and polynomial parsing checks.
- `test_div` includes several hand-built constraint/projection cases, then calls `test_elimination`.
- `test_coalesce` loops over `coalesce_tests`, then calls unbounded-wrapping and special coalescing regressions.
- `test_schedule` is a large scheduler regression suite; it uses `test_one_schedule`, direct scheduler calls, option mutation, special schedule comparison, conditional validity checks, and final targeted regressions.
- `test_aff` is a multiplexer over affine/piecewise/multi-union operation suites before a few direct affine normalization/gist checks.
- `test_bind`, `test_unbind`, `test_locus`, and similar functions aggregate narrow table-driven suites.

Error handling is mixed. Some paths use explicit `if (x < 0) return -1`; others rely on `assert`, especially for historical regression tests where a failed construction or equality indicates an internal failure. Several tests compare against expected output using `isl_die(ctx, isl_error_unknown, ...)` or `isl_die(ctx, isl_error_internal, ...)` before returning failure.

## State And Mutation

Most state is local and owned through isl reference-counted objects, freed in the same function. Important mutable state visible in this chunk includes:

- `srcdir` imported through `isl_srcdir.c`; `get_filename` builds `srcdir/test_inputs/<name>.<suffix>` paths for `.omega` and `.polylib` tests.
- `isl_ctx *ctx` is passed through all tests and supplies allocation, parsing, options, and error reporting.
- Several tests intentionally mutate context options and restore them:
  - `test_convex_hull_algo` temporarily sets `ctx->opt->convex`.
  - `test_coalesce_unbounded_wrapping` uses `isl_options_get/set_coalesce_bounded_wrapping`.
  - `test_schedule` mutates `ctx->opt->schedule_parametric`, `ctx->opt->schedule_outer_coincidence`, and `ctx->opt->schedule_algorithm`; it also uses option accessors for schedule maximize coincidence and coalescing.
  - `test_schedule_whole` and `test_schedule_incremental` temporarily toggle `schedule_whole_component`.
  - `test_bin_upma_fail` temporarily sets `ISL_ON_ERROR_CONTINUE`.
  - `test_coalescing_schedule` temporarily sets `schedule_treat_coalescing`.
- Some tests inspect private object fields:
  - `set->n` in coalescing tests checks single-disjunct results.
  - `map->n` and `map->p[0]` in gist tests inspect disjunct and div counts.
  - `bset->n_div` in integer-division and affine-hull tests checks internal div elimination.

The option mutations are local but risky: early returns before restoration can leak modified scheduler or coalescing settings into later tests. Most code restores after the target call, but not every mutation is protected by a `goto cleanup` style path.

## Dependencies

This chunk includes and depends on:

- C runtime headers: `assert.h`, `stdio.h`, `limits.h`.
- isl private headers: `isl_ctx_private.h`, `isl_map_private.h`, `isl_aff_private.h`, `isl_space_private.h`, `isl_constraint_private.h`, `isl_options_private.h`, `isl_vertices_private.h`, `isl_ast_build_expr.h`.
- isl public headers: `isl/id.h`, `isl/set.h`, `isl/flow.h`, `isl/polynomial.h`, `isl/union_set.h`, `isl/union_map.h`, `isl/schedule.h`, `isl/schedule_node.h`, `isl/ast_build.h`, `isl/val.h`, `isl/ilp.h`, `isl/options.h`.
- Local isl implementation/test helpers: `isl_factorization.h`, `isl_srcdir.c`, `check_reparse_templ.c`, `check_reparse_test_templ.c`, `check_parse_fail_test_templ.c`, `isl_test_plain_equal_templ.c`, `isl_test_list_templ.c`.
- External test data files under `test_inputs` accessed by `get_filename`, including `set.omega`, `application*.omega`, `affine*.polylib`, and `convex*.polylib`.

Core isl API families used in this chunk include set/map parsing, equality/subset/disjoint checks, basic set/map construction, constraints, projection, div computation/removal, hull/gist/coalesce/closure, lexicographic min/max, optimization values, flow/dependence analysis, schedule constraints/schedule tree access, affine/piecewise/multi-union expression algebra, binding/unbinding, vertices, union map/set operations, and polynomial/quasipolynomial evaluation.

## Risks And Edge Cases

- The chunk relies heavily on exact string parsing and exact equality semantics. Changes in isl printer/parser normalization, even semantically equivalent changes, can affect expected comparisons.
- The tests intentionally use private fields and private headers. Internal representation changes in isl can break these tests even when public semantics remain valid.
- Many tests use `assert` rather than structured error returns. In builds with `NDEBUG`, some checks may disappear, changing test coverage and failure behavior.
- Option mutation on `ctx` can contaminate later tests if an error path exits before restoring the original value.
- Some tests read sequentially from input files and assume exact file layout/order. Missing, reordered, or differently normalized test input data will fail the tests.
- There are many table-driven cases with large string literals. These are hard to review mechanically and can hide malformed input or overly strict expectations.
- The tests frequently use private integer-division counts and single-disjunct counts as regressions. These are brittle but intentional, guarding against old crashes, dropped disjuncts, and inaccurate simplifications.
- The scheduler tests validate strong behavioral properties through derived dependence deltas and lexicographic checks, but they can still be sensitive to legal alternative schedules unless the test compares against a specific expected schedule.
- Several functions check for `!object` after freeing the object and rely on the pointer value still being non-null as a proxy for earlier success. This is a common idiom in this file but not a general safe ownership pattern.

## Unresolved Cross-Chunk References

- `test_eval_aff` starts at line 8428 but its implementation is outside this chunk. The `aff_eval_tests` table is fully visible here, but the loop and assertions that consume it are in the next chunk.
- The file-level `main` function and final orchestration of all tests are outside this chunk, so the exact execution order for these functions is unresolved here.
- Later evaluation, output, sample/slice/eliminate/conversion/AST/schedule-tree/domain-hash/universe/chambers tests are declared by `rg` beyond line 8428 but not visible in this chunk.
- Template-generated functions are included here but their source templates are external files; this chunk shows their instantiation points and expected generated helper names, not the template bodies.
- Input fixtures under `test_inputs` are referenced but not included in this chunk; their exact contents are external dependencies.


### chunk_f2479997fc5f_0002 lines 8429-10797

# Chunk Research: chunk_f2479997fc5f_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_test.c`
Line range: 8429-10797

## Scope

This chunk is the final section of `isl_test.c`. It starts in the closing body of the affine evaluation tests and continues through the executable test registry and `main`. The code is a regression and API conformance test driver for isl objects: sets, maps, affine expressions, AST generation, schedule trees, tiling, dual/coefficients, vertices/chambers, and option-dependent behavior.

## APIs And Test Surfaces Defined Here

- Evaluation/output:
  - `test_eval` wraps earlier chunk functions `test_eval_1`, `test_eval_2`, `test_eval_3`, and the tail of `test_eval_aff`.
  - `output_tests`, `test_output_set`, `test_output_ma`, `test_output_mpa`, and `test_output` validate set/multi-affine/multi-piecewise-affine string printing, reparsing, and C-format `isl_pw_aff` printing.
  - `test_sample` validates `isl_basic_set_sample` on a high-coefficient nontrivial basic set by checking non-emptiness and subset relation.
  - `test_empty_projection`, `test_slice`, `test_eliminate`, `test_deltas_map`, and `test_residue_class` cover projection of known-empty sets, dimension relations (`equate`, `oppose`, `order_gt`), elimination, delta maps, and residue class detection.

- Parameter and list behavior:
  - `test_align_parameters_1`, `test_align_parameters_2`, and `test_align_parameters` check parameter insertion/alignment on nested tuple spaces and multi-aff construction from unaligned aff lists.
  - `test_drop_unused_parameters` verifies unused parameter dropping for `isl_basic_set`, `isl_set`, and `isl_pw_aff` using plain equality.
  - `test_list` exercises `isl_id_list_alloc/add/insert/drop/get_id/n_id` and relies on identity-preserving `isl_id` references.

- Conversion:
  - `test_ma_conversion`, `set_conversion_tests`, `test_set_conversion`, `conversion_tests`, `test_map_conversion`, `mpa_conversion_tests`, `test_mpa_conversion`, `umap_mupa_conversion_tests`, `test_union_map_mupa_conversion`, and `test_conversion` validate round trips among `isl_multi_aff`, `isl_basic_set`, `isl_set`, `isl_map`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_map`, and `isl_multi_union_pw_aff`.
  - `test_curry` checks that currying produces a non-equal basic map and does not accidentally preserve the original representation.
  - `pullback_tests` and `test_pullback` validate `isl_multi_aff_pullback_multi_aff`, including floor division composition and parameterized/named tuple cases.

- AST and code generation:
  - `test_ast` checks AST expression negation/subtraction printing and expression equality.
  - `test_ast_build` ensures `isl_ast_build_expr_from_set` returns a valid expression even for an empty set.
  - `struct isl_test_codegen_data`, `before_for`, `after_for`, `count_for`, and `select_first` are local callbacks used by AST generation tests.
  - `test_ast_gen1` validates before/after for-loop callbacks, annotations, schedule-space consistency, descendant traversal, and bottom-up AST rewriting.
  - `test_ast_gen2` checks generation with integrally disjoint but rationally overlapping domains and schedule options.
  - `test_ast_gen3` checks unroll minimization through an `at_each_domain` callback count.
  - `test_ast_gen4` toggles `ast_build_exploit_nested_bounds` and verifies whether an outer `if` node is emitted.
  - `create_leaf`, `test_ast_gen5`, and `test_ast_expr` cover recursive leaf generation and guarded min/max expression combination.
  - `test_ast_gen` aggregates the AST generation cases.

- Piecewise affine and multi-affine behavior:
  - `test_pw_multi_aff` validates output-dimension dropping from `isl_pw_multi_aff`.
  - `test_multi_pw_aff_1`, `test_multi_pw_aff_2`, `test_multi_pw_aff_3`, `multi_pw_aff_box_tests`, `test_multi_pw_aff_box`, and `test_multi_pw_aff` cover mixed-domain parsing, explicit-domain dimension involvement, zero-dimensional multi-union-pw-aff construction, and reconstructing box maps from min/max multi-piecewise affine bounds.

- Simplification, lexopt, divs, schedule trees:
  - `test_simplify_1`, `test_simplify_2`, and `test_simplify` are regression tests for simplification of hidden-empty sets and equality elimination.
  - `test_partial_lexmin` protects `isl_basic_map_partial_lexmin` with a GBR context from invalid sample values.
  - `test_compute_divs` checks existential div computation under implicit parameter equalities.
  - `test_schedule_tree`, `test_schedule_tree_prefix`, `test_schedule_tree_group_1`, `test_schedule_tree_group_2`, and `test_schedule_tree_group` validate schedule map extraction, zero-dimensional prefix schedules, grouping, nested grouping, and subtree expansion.

- Duals, tiling, hashes, universe, chambers:
  - `coef_tests`, `sol_tests`, and `test_dual` cover `isl_basic_set_coefficients` and `isl_basic_set_solutions`.
  - `tile_tests` and `test_tile` cover schedule band tiling under `tile_scale_tile_loops` and `tile_shift_point_loops`.
  - `test_domain_hash` compares tuple domain hash to the hash of the domain space.
  - `test_universe` checks universe detection through existentially quantified constraints.
  - `chambers_tests`, `add_cell`, `check_pairwise_disjoint`, and `test_chambers` validate that chambers from `isl_vertices_foreach_disjoint_cell` are pairwise disjoint.

- Executable driver:
  - `tests[]` is the global ordered test registry. It includes many functions defined in earlier chunks plus the functions defined in this chunk.
  - `main` creates default isl options, parses command-line options with `isl_options_parse(..., ISL_ARG_ALL)`, allocates an `isl_ctx`, prints each test name, runs each registered test, frees the context, and returns `0` on success or `-1` on first failure.

## Control Flow

Most functions follow the same pattern: parse isl objects from string literals, apply one or more isl API transformations, compare the result against an expected object or invariant, free all owned isl objects, and return `0`/`isl_stat_ok` on success or `-1`/`isl_stat_error` on failure. Failures are normally reported with `isl_die(ctx, isl_error_unknown, ...)`, after which the function returns an error.

Aggregator functions are shallow and fail fast:

- `test_eval` calls the evaluation subtests sequentially.
- `test_align_parameters`, `test_conversion`, `test_ast_gen`, `test_multi_pw_aff`, `test_simplify`, and `test_schedule_tree_group` call their local subtests and return immediately on the first negative status.
- `test_output`, `test_tile`, `test_dual`, and several conversion tests iterate over static test vector arrays.

The executable-level control flow is centralized in `tests[]` and `main`: `main` iterates through the array in declaration order, prints the human-readable name, and jumps to a shared error path on the first failing function. There is no per-test isolation beyond using one shared `isl_ctx`.

AST generation has callback-driven flow:

- `before_for` runs before each generated loop, increments depth/count state, validates schedule-space consistency by comparing the schedule range with `isl_ast_build_get_schedule_space`, and returns an `isl_id` annotation.
- `after_for` runs after each generated loop, validates callback ordering and annotation depth, and returns the node or a freed error node.
- `count_for` traverses descendants top-down and counts `isl_ast_node_for` nodes.
- `select_first` maps descendants bottom-up and replaces block nodes with their first child.
- `create_leaf` recursively generates an inner AST from the current build schedule and rejects any generated loop.

## State And Mutability

- Test data is mostly immutable static string arrays and anonymous structs: `output_tests`, conversion test arrays, `pullback_tests`, `multi_pw_aff_box_tests`, `coef_tests`, `sol_tests`, `tile_tests`, and `chambers_tests`.
- `struct isl_test_codegen_data` is mutable callback state for AST generation. It tracks `depth`, `before`, and `after` counts and is expected to end with exactly three loop callbacks in `test_ast_gen1`.
- The shared `isl_ctx` carries global option state. This chunk explicitly mutates and restores:
  - `ast_build_exploit_nested_bounds` in `test_ast_gen4`.
  - `ast_build_detect_min_max` in `test_ast_expr`.
  - `tile_scale_tile_loops` and `tile_shift_point_loops` in `test_tile`.
- The test runner uses one `isl_ctx` for all tests. Because option state is shared, tests that mutate options must restore their original values before returning. This chunk does restore those options on the success path, but early failures before restoration would leave the process exiting through `main`'s error path.
- isl objects follow ownership-transfer conventions. Functions frequently pass owned objects into transformation calls and then free the returned object after comparison.

## Dependencies

This chunk depends heavily on the isl C API families for:

- Context/options: `isl_ctx`, `isl_options_*`, `isl_ctx_alloc_with_options`, `isl_ctx_free`.
- Sets/maps/basic objects: `isl_set`, `isl_basic_set`, `isl_map`, `isl_basic_map`, `isl_union_set`, `isl_union_map`.
- Affine objects: `isl_aff`, `isl_pw_aff`, `isl_multi_aff`, `isl_pw_multi_aff`, `isl_multi_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_union_pw_aff`, `isl_multi_val`.
- Schedule trees and ASTs: `isl_schedule`, `isl_schedule_node`, `isl_ast_build`, `isl_ast_node`, `isl_ast_expr`.
- Vertices/chambers: `isl_vertices`, `isl_cell`.
- Lists/IDs/spaces: `isl_id`, `isl_id_list`, `isl_space`, `isl_basic_set_list`, `isl_union_set_list`.
- Utility macros/types from earlier includes: `ARRAY_SIZE`, `isl_bool`, `isl_stat`, `isl_size`, `isl_int`, `isl_error_unknown`, dimension enums, AST node/op enums, and ownership annotations such as `__isl_give`, `__isl_take`, and `__isl_keep`.

The chunk also depends on helper functions and test functions defined in earlier chunks of the same source file:

- Comparison helpers such as `map_check_equal`, `val_check_equal`, and likely other helpers used by earlier test groups.
- Test functions referenced in `tests[]` but not defined in this chunk, including `test_flow`, `test_val`, `test_fixed`, `test_equal`, `test_disjoint`, `test_product`, `test_dim_max`, `test_aff`, `test_injective`, `test_schedule_whole`, `test_schedule_incremental`, `test_union_map`, `test_union_pw`, `test_locus`, `test_parse`, `test_sv`, `test_recession_cone`, `test_affine_hull`, `test_simple_hull`, `test_coalesce`, `test_factorize`, `test_subset`, `test_subtract`, `test_intersect`, `test_lexmin`, `test_min`, `test_min_mpa`, `test_gist`, `test_pwqp`, `test_lift`, `test_bind`, `test_unbind`, `test_bound`, `test_get_list`, `test_union`, `test_split_periods`, `test_lex`, `test_bijective`, `test_dep`, `test_read`, `test_bounded`, `test_construction`, `test_dim`, `test_application`, `test_convex_hull`, `test_closure`, and `test_isl_bool`.
- The start of `test_eval_aff` and the `aff_eval_tests` array precede this chunk; only the loop tail and cleanup/return are visible here.

## Risks And Edge Cases

- This is a single-process test driver with shared `isl_ctx` option state. If an option-mutating test fails before restoring options, subsequent tests would not run because `main` exits immediately; this is acceptable for this executable but means failure diagnostics can depend on test order.
- Several tests check pointer identity or exact printed strings, not just semantic equality. `test_list` checks that retrieved IDs are the same pointers as originally inserted. `test_output` compares a C-format expression string exactly. These tests can fail on otherwise semantically equivalent implementation changes.
- Many regression inputs use large coefficients, floor divisions, existential variables, and parameterized spaces. They are intentionally sensitive to simplification, integer/rational disjointness, and div normalization behavior.
- Some functions test only "does not crash/fail" semantics, such as `test_partial_lexmin`, `test_compute_divs`, `test_schedule_tree`, and `test_multi_pw_aff_3`, by freeing the result and checking that the pointer was non-null after free. That pattern is valid in this file's style because the pointer value is inspected after free only for nullness, but it is easy to misread as unsafe dereference.
- Callback tests rely on exact AST structure counts. Optimizations in AST generation that change block/loop structure without changing semantics may require updating expected counts.
- `test_tile` restores tiling options only after the loop completes successfully. A failure within the loop exits before restoration, but the process exits immediately afterward.
- `tests[]` has no sentinel; `main` relies on `ARRAY_SIZE(tests)`. Any future manual modification must keep function pointer signatures compatible with `int (*)(isl_ctx *)`.

## Unresolved Cross-Chunk References

- The chunk begins inside a function that was opened earlier. The visible code uses `aff_eval_tests`, `isl_pw_aff_eval`, and `val_check_equal`; the array declaration and function entry are outside this chunk.
- The executable registry at lines 10691-10774 is a whole-file integration point. It references a large number of test functions defined earlier in `isl_test.c`; this chunk cannot verify their local invariants, only that they are registered here.
- Header includes, macro definitions, option argument declarations (`isl_options_args`), ownership annotations, and helper comparison functions are outside the chunk.
- The meaning of individual `tests[]` ordering dependencies is partly cross-chunk. This chunk shows the final order, but any setup assumptions inside earlier test functions are outside this line range.

