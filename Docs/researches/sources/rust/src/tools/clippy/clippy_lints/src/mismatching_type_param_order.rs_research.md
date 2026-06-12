# Research: sources/rust/src/tools/clippy/clippy_lints/src/mismatching_type_param_order.rs

## Purpose
Implements `MISMATCHING_TYPE_PARAM_ORDER`, warning when an impl uses generic type names from the target type declaration but in different positional order.

## Important APIs/Data Structures
`TypeParamMismatch` is the late pass. It collects impl self-type generic arguments into `impl_params`, obtains declared type params from `tcx.generics_of(defid).own_params`, and uses an `FxHashMap` name-to-index lookup. `mismatch_param_name` checks whether a name exists at another index.

## Control Flow
`check_item` filters to non-expanded impls for resolved struct, enum, or union self types with simple type path arguments. It returns early on complex generic arguments. For each impl generic argument, it compares its name and index against the type declaration and emits a help message when they differ.

## Dependencies
Uses HIR item/type paths, `DefKind`, rustc generic metadata, `GenericParamDefKind`, `FxHashMap`, and diagnostic help output.

## Integration Points
Registered with `declare_lint_pass!(TypeParamMismatch => [MISMATCHING_TYPE_PARAM_ORDER])` as a late item lint.

## Risks
The lint intentionally ignores complex arguments, const/lifetime params, aliases, and expansions. It assumes similar names indicate intent, which may create pedantic false positives when impl-local names are deliberately reused differently.

## Test/Build Signals
Tests should cover structs/enums/unions, correct order, swapped order, repeated names, complex arguments that bail out, const/lifetime generics, macro-generated impls, and impls for non-ADT paths.
