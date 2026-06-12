# Research: sources/llvm-project/polly/lib/External/isl/isl_fold.c

## Purpose

`isl_fold.c` implements quasipolynomial reductions, chiefly min/max folds over lists of `isl_qpolynomial` objects, plus piecewise and union piecewise fold behavior through isl templates. It provides construction, reference management, dimensional manipulation, folding, evaluation, optimization, coverage checks, morphing, scaling, and map-application helpers.

## Important APIs and Data Structures

- `isl_qpolynomial_fold` contains a reference count, `enum isl_fold` type, domain `isl_space`, and `isl_qpolynomial_list`.
- `isl_fold_type_negate()` swaps min and max when multiplying by a negative value.
- Construction and lifetime APIs include `isl_qpolynomial_fold_empty()`, `isl_qpolynomial_fold_alloc()`, `copy()`, `dup()`, `cow()`, and `free()`.
- Domain/list helpers include take/restore helpers, `reset_domain_space()`, `set_dim_name()`, `drop_dims()`, `insert_dims()`, `move_dims()`, `substitute()`, `realign_domain()`, and `lift()`.
- Folding APIs include `isl_qpolynomial_fold_fold()`, `isl_qpolynomial_fold_fold_on_domain()`, `isl_pw_qpolynomial_fold_fold()`, and union fold variants.
- Evaluation/optimization APIs include `isl_qpolynomial_fold_eval()`, `isl_qpolynomial_fold_opt_on_domain()`, `isl_pw_qpolynomial_fold_size()`, and `isl_pw_qpolynomial_fold_covers()`.
- Template inclusions generate `isl_pw_qpolynomial_fold` and `isl_union_pw_qpolynomial_fold` operations.

## Control Flow

Construction builds an empty or single-polynomial fold, then most mutators take the list or domain space, map the corresponding operation over each quasipolynomial, and restore the updated component through copy-on-write. Folding validates equal type and space, handles empty and NaN cases, and either concatenates lists or uses `merge_lists()` to remove dominated polynomials on a domain.

Sign and dominance reasoning starts in `isl_qpolynomial_sign()`: constants are handled directly, affine forms are bounded through LP, and simple recursive polynomial cases attempt sign propagation from a lower bound. Piecewise folding partitions overlapping pieces, folds on intersections, and preserves non-overlapping pieces. Map application wraps a map domain, inserts input dimensions, intersects with the fold domain, and computes a bound, while union application loops over compatible map/fold parts.

## Dependencies

The file depends on isl private map, union map, polynomial, point, space, LP, sequence, matrix, value, vector, and config headers. It relies on qpolynomial list templates, piecewise templates, union-single/eval templates, LP optimization, set intersections/subtractions, morph/reordering support, and rational `isl_val` scaling.

## Integration Points

This is the reduction backend for `isl_pw_qpolynomial_fold` and `isl_union_pw_qpolynomial_fold` APIs used by counting, bounds, and piecewise polynomial consumers. It integrates with `isl_pw_templ.c` for common piecewise behavior and with map/union-map application APIs to push folds through relations.

## Risks

Dominance pruning is conservative and depends on sign detection; an incorrect sign proof can drop needed polynomial alternatives. Fold type must flip on negative scaling or min/max semantics become wrong. Copy-on-write take/restore helpers temporarily detach internals, so error paths must free partially detached spaces/lists correctly. Piecewise partitioning can create many cells, and map application relies on strict tuple compatibility.

## Test and Build Signals

Build signals include successful expansion of all piecewise and union templates. Tests should cover empty folds, NaN folds, min/max negation under negative scaling, overlapping piecewise folds, dominance pruning, evaluation at points, bounded/unbounded optimization, dimension insert/drop/move/substitute, morph/realign operations, and map/union-map application with both compatible and incompatible spaces.
