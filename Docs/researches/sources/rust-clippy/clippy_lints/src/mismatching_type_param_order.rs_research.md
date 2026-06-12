# Research: sources/rust-clippy/clippy_lints/src/mismatching_type_param_order.rs

## Purpose
Implements `MISMATCHING_TYPE_PARAM_ORDER`, a pedantic lint that warns when an `impl` block names generic type arguments like the target type's parameters but in a different positional order.

## Important APIs/Data Structures
`TypeParamMismatch` is the late lint pass. It uses a vector of impl argument names/spans and an `FxHashMap<&String, usize>` mapping declared type parameter names to positions. `mismatch_param_name` checks whether a same-named parameter appears at a different index.

## Control Flow
`check_item` filters to non-expanded impl blocks whose self type is a resolved path with generic arguments. It collects only simple type path arguments; any complex type argument aborts the lint. It then resolves the self type to a struct, enum, or union, gathers its own type parameters from `generics_of`, and emits a lint for each impl argument whose name collides with a target type parameter at a different index.

## Dependencies
The lint depends on rustc HIR item/type path structures, definition resolution, `GenericParamDefKind`, and Clippy diagnostics via `span_lint_and_help`.

## Integration Points
It is registered with `declare_lint_pass!(TypeParamMismatch => [MISMATCHING_TYPE_PARAM_ORDER])`. It runs as a late lint because it needs resolved definitions and type generics.

## Risks
Coverage is intentionally limited to simple generic arguments. It ignores lifetimes, const parameters, tuples, associated types, and complex type expressions. The help text indexes into `type_param_names[i]`, so correctness depends on the impl argument count aligning with collected type parameter positions in linted cases.

## Test/Build Signals
Tests should cover swapped type parameters, correct order, renamed non-conflicting impl parameters, complex generic arguments that should be skipped, enum/union targets, macro expansions, and mixed lifetime/const generics.
