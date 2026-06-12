# Research: sources/rust-clippy/clippy_lints/src/only_used_in_recursion.rs

## Purpose
Finds parameters, including `self`, whose only meaningful use is passing a derived value into recursive calls of the same function or method.

## Important APIs/Data Structures
`OnlyUsedInRecursion` owns `Params`, which indexes `Param` records by parameter `HirId` and `(function DefId, index)`. `Usage` records recursive-call argument positions. `FnKind` distinguishes free functions, trait functions, and trait impl functions with matching generic arguments.

## Control Flow
`check_body` registers non-underscore simple parameters for the current top-level body, skipping implicit trait `self` where removal is not local. `check_expr` follows each parameter use through side-effect-free primitive operations, casts, borrows, and field access until it reaches a recursive call; any other use removes the parameter from consideration. `check_body_post` resolves dependency cycles between parameter positions and emits either parameter or self diagnostics.

## Dependencies
Uses HIR parent/use lookup, typeck node args, local resolution, primitive type checks, trait item metadata, and diagnostics suggestions.

## Integration Points
Handles methods, trait definitions, and trait impl methods while avoiding nested-body premature reporting.

## Risks
Known false negatives include closures, complex break control flow, non-primitive operators, struct pattern bindings, and path-qualified recursion.

## Test/Build Signals
Tests should cover free recursion, method recursion, self receiver, parameter swapping, trait impl generics, side-effect uses, assignments, closures, nested bodies, and underscore suggestions.
