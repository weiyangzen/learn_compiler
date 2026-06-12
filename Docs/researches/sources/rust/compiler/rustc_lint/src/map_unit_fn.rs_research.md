# Research: sources/rust/compiler/rustc_lint/src/map_unit_fn.rs

## Purpose

`map_unit_fn.rs` implements the `map_unit_fn` late lint, warning when an `Iterator::map` call is used as a statement and maps items with a function or closure returning `()` or `!`. This usually means the iterator is discarded and the user likely intended `for_each`.

## Important APIs and Data Structures

The lint is `MAP_UNIT_FN`, implemented by `MapUnitFn`. It inspects `hir::StmtKind::Semi` containing `ExprKind::MethodCall`. It uses type-dependent resolution to confirm the called method is the diagnostic item `IteratorMap`, and it checks callable types through `ty::Closure` and `ty::FnDef`. The diagnostic payload is `MappingToUnit`.

## Control Flow

`check_stmt` filters to semicolon statements of the form `receiver.map(arg)`. It rejects macro-expanded spans, non-`map` names, receivers that do not resolve to slice iterator methods through `is_impl_slice`, and calls not resolved to `Iterator::map`. It then extracts the argument function signature, checks the output for unit or never, and emits labels for the function, argument, and `map` call plus a suggestion over the method name.

## Dependencies

It relies on HIR expression kinds, `rustc_middle::ty`, diagnostic symbols, and `LateContext` type checking APIs.

## Integration Points

The pass runs during late linting after type checking. It integrates with `lints.rs` for `MappingToUnit` and with compiler diagnostic items for `IteratorMap`.

## Risks

The lint is narrow: `is_impl_slice` restricts detection to slice iterator implementations, so broader iterator cases are intentionally or accidentally missed. False positives are mitigated by requiring statement position and type-resolved `Iterator::map`.

## Test/Build Signals

Build validates `type_dependent_def_id`, closure signature, and diagnostic fields. UI tests should verify closures, function items, never-returning callbacks, macro suppression, and non-slice/non-iterator method calls.
