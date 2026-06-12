# Research: sources/rust/src/tools/clippy/clippy_lints/src/only_used_in_recursion.rs

## Purpose
Finds function parameters, including `self`, whose only meaningful uses are as arguments to recursive calls.

## Important APIs/data structures
`OnlyUsedInRecursion` tracks the top-level body and a `Params` table indexed by parameter `HirId` and `(DefId, index)`. `Param` records function identity, kind, parameter index, ident, lint flag, and recursive uses. `FnKind` distinguishes free functions, trait functions, and trait impl methods with matching generic args.

## Control flow
`check_body` registers eligible parameters. `check_expr` follows each parameter use through side-effect-free wrappers until it reaches a recursive call, safe assignment/update, or a disqualifying use. Recursive argument positions are recorded. `check_body_post` resolves cross-parameter cycles, disables linting for unused or non-recursive-dependent parameters, and emits either parameter or self-specific diagnostics.

## Dependencies
Uses HIR body/impl/trait nodes, `get_expr_use_or_unification_node`, typeck adjustments and primitive checks, generic argument matching, and rustc `DefId` identity.

## Integration points
Runs as a late body/expression lint and delays reporting until the outer body completes so nested bodies do not prematurely flush state.

## Risks
The lint is heuristic and documented as under-tested. It misses closures, non-primitive operations, path-qualified recursion, struct pattern bindings, and some control-flow patterns; unsupported uses disable linting to avoid false positives.

## Test/build signals
Tests should cover direct recursion, swapped parameters, self recursion, trait methods, impl trait methods, generic arguments, side-effect-free expressions, assignments, closures, nested bodies, and underscore parameters.
