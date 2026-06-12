# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_build_expr.c

## Purpose

`isl_ast_build_expr.c` converts isl affine, set, piecewise affine, multi-affine, and executed-schedule objects into `isl_ast_expr` or user `isl_ast_node` objects under an `isl_ast_build` context. It is responsible for producing readable and simplified AST expressions for arithmetic, constraints, boolean guards, conditional selects, min/max forms, function calls, array accesses, member accesses, and default user nodes.

The file is strongly context-sensitive: it uses `build->domain`, generated constraints, iterator ids, stride/fixed-value information, and internal/external schedule mappings to simplify expressions and preserve correctness while constructing printable AST syntax.

## Important APIs/Data Structures

- `isl_ast_expr_from_aff` constructs arithmetic expressions from `isl_aff`, including rational extraction, modulo extraction, div handling, term ordering, and constant folding.
- `isl_ast_build_expr_from_basic_set`, `isl_ast_build_expr_from_set_internal`, and `isl_ast_build_expr_from_set` construct boolean guard expressions from basic sets or sets.
- `isl_ast_build_expr_from_pw_aff_internal` and `isl_ast_build_expr_from_pw_aff` construct expressions for piecewise affine values using select expressions and optional min/max detection.
- `isl_ast_build_call_from_multi_pw_aff`, `isl_ast_build_access_from_multi_pw_aff`, `isl_ast_build_call_from_pw_multi_aff`, and `isl_ast_build_access_from_pw_multi_aff` build call/access AST expressions from affine maps.
- `isl_ast_build_call_from_executed` converts a single-valued executed schedule map into a user AST node.
- Internal helper structs include `isl_ast_add_term_data`, `isl_extract_mod_data`, `isl_parallel_stat`, `isl_ast_extract_rational_data`, `isl_ast_add_terms_data`, `isl_ast_coefficients_of_sign_data`, `isl_from_pw_aff_piece`, and `isl_from_pw_aff_data`.

## Control Flow

Arithmetic expression construction starts in `isl_ast_expr_from_aff`. It initializes positive and negative expression accumulators, extracts rational fragments for non-integer affine coefficients, optionally extracts hidden modulo computations when `ast_build_prefer_pdiv` is enabled, then adds all non-zero parameter, iterator, and div terms. Div terms are routed through `var_div`, which prefers positive-division operations when the numerator or an equivalent opposite/shifted numerator is non-negative over the build domain. Constants are added last with small simplifications for zero, one, and negative coefficients.

Modulo extraction is a large heuristic pipeline. `extract_modulos` scans affine div coefficients looking for forms equivalent to `f * m * floor(a / m)`. `try_extract_mod` tries to find a non-negative modulo argument from the build-domain constraints, including constraints parallel or opposite to the div expression and some partial sums of constraints. If no useful domain constraint is found, `extract_nonneg_mod` checks the div numerator or its opposite directly. Successful extraction rewrites the affine expression and adds explicit `pdiv_r` modulo expressions to positive or negative accumulators.

Constraint expression construction starts with `isl_ast_expr_from_constraint`. Equality constraints that encode a stride form such as `e - d floor(e/d) = 0` are turned into `zdiv_r(e, d) == 0`. Other equalities and inequalities pass through `isl_ast_expr_from_constraint_no_stride`, which splits positive and negative affine terms, adds the constant to the shorter side when useful, and emits `==`, `>=`, or flipped `<=` expressions for more natural output.

Set expression construction first handles empty or unconstrained cases, then sorts constraints so constraints involving integer divisions are generally emitted later. As each constraint is converted, its set is added to a copied build's generated/domain constraints, allowing later constraints to simplify against earlier ones. For unions, `isl_ast_build_expr_from_set_internal` builds disjunctions and progressively subtracts previous disjuncts from the active domain so later pieces can drop overlap-prevention constraints.

Piecewise affine construction in `isl_ast_build_expr_from_pw_aff_internal` gists and coalesces the input, collects pieces with `ast_expr_from_pw_aff`, merges adjacent/equivalent domains, detects min/max groups when enabled, sorts pieces by domain complexity, and builds nested `select` expressions. Intermediate select branches restrict a copied build by the branch domain before constructing the branch value expression.

Call/access construction validates or maps external schedule domains, names input dimensions with build iterator ids, derives the callee or array from the output tuple id, then appends each output component as an argument/index expression. Wrapped range relations are interpreted as member accesses before constructing the final access expression.

## Dependencies

- Public isl headers: `isl/id.h`, `isl/space.h`, `isl/constraint.h`, `isl/ilp.h`, and `isl/val.h`.
- Private/local headers: `isl_ast_build_expr.h`, `isl_ast_private.h`, `isl_ast_build_private.h`, and `isl_sort.h`.
- Depends on `isl_ast_build.c` helpers for domains, generated restrictions, schedule-map pullbacks, iterator ids, gist/specialization, non-negativity checks, and call-from-executed support.
- Uses isl options such as `ast_build_prefer_pdiv` and `ast_build_detect_min_max` to control expression form.

## Integration Points

- Public expression APIs consume schedules, access relations, guards, and piecewise values produced by AST node generation.
- `isl_ast_build_call_from_executed` is the fallback leaf creator used when no user `create_leaf` callback supplies a node.
- `isl_ast_build_expr_from_set` accepts external schedule-space sets and pulls them back through `isl_ast_build_get_schedule_map_multi_aff` when loops have been eliminated or not fully emitted.
- Generated-constraint restriction links expression building back to build-state refinement: earlier emitted constraints simplify later constraints and piecewise branch values.
- `isl_ast_private.h` AST constructors are used throughout to allocate integer, id, unary, binary, n-ary op, select, call, access, member, min, and max expressions.

## Risks

- Division and modulo rewriting is correctness-sensitive. Positive-division forms require proven non-negativity over `build->domain`; otherwise integer division semantics can change.
- The modulo extraction heuristics intentionally ignore or simplify some constraint details. They must never extract a modulo unless the replacement expression is equivalent under the build domain.
- Constraint-order-dependent simplification is valid for conjunctions, but changing sort order or generated restriction behavior can alter printed forms and expose latent simplification assumptions.
- Piecewise expression construction rejects void expressions and avoids min/max detection for rational affine forms; relaxing these checks can produce expressions outside their valid domains.
- External/internal schedule mismatch checks in call/access builders protect against wrong-dimensional expressions. Bypassing them can generate calls with invalid iterator references.
- The file manipulates internal `isl_ast_expr` fields directly in a few places, such as accessing op argument lists for nested select construction. Changes to AST expression layout require coordinated updates.

## Test/Build Signals

- Build coverage should compile this file with both private headers and the AST private constructors.
- Arithmetic tests should cover affine expressions with parameters, iterators, divs, negative coefficients, rational coefficients, zero constants, and non-unit denominators.
- Division/modulo tests should run with `ast_build_prefer_pdiv` both enabled and disabled, including non-negative numerators, opposite numerators, shifted numerators, and extracted modulo terms.
- Guard tests should cover empty sets, unconstrained sets, equalities, inequalities, stride constraints, integer divisions, and unions with overlapping or disjoint disjuncts.
- Piecewise tests should cover select construction, equivalent-domain merging, min/max detection enabled and disabled, rational pieces, and void-expression rejection.
- Call/access tests should cover tuple ids, missing tuple ids, member accesses through wrapped ranges, schedule-map pullbacks after eliminated loops, and default user-node creation from executed maps.
