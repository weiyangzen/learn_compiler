# Research: sources/rust/compiler/rustc_lint/src/foreign_modules.rs

## Purpose

`foreign_modules.rs` implements the `clashing_extern_declarations` lint, which detects multiple extern function declarations that resolve to the same linked symbol but have structurally incompatible types.

## Important APIs/Data Structures

The module exposes `provide` to install the `clashing_extern_declarations` query provider and `get_lints` to return the lint list. `ClashingExternDeclarations` tracks first-seen extern declarations by symbol name. `SymbolName` distinguishes normal item names from names supplied by `#[link_name]`. Structural comparison is implemented by `structurally_same_type` and `structurally_same_type_impl`.

## Control Flow

The provider iterates all HIR foreign items in the crate. Each foreign function is inserted by its codegen symbol name; if that symbol was already seen, the pass compares the existing and current declaration types. If `structurally_same_type` returns false, it chooses spans from either the item name or `link_name` attribute and emits `CLASHING_EXTERN_DECLARATIONS`. Structural comparison recursively unwraps transparent newtypes when safe, compares `repr(C)` ADTs by fields, handles arrays, slices, raw pointers, references, function definitions, and nullable-pointer layout optimizations.

## Dependencies

The file depends on HIR foreign items, codegen function attributes, symbol names via `Instance`, type/layout queries, `types::transparent_newtype_field`, `types::nonnull_optimization_guaranteed`, `types::repr_nullable_ptr`, and stack-safety recursion through `ensure_sufficient_stack`.

## Integration Points

This lint runs as a query provider rather than a normal visitor pass. It integrates with crate item collection, codegen symbol naming, FFI type representation logic in `types`, and diagnostics `BuiltinClashingExtern` and `BuiltinClashingExternSub`.

## Risks

Structural type equivalence is conservative and ABI-sensitive. Overly permissive comparison can hide real ABI mismatches, while overly strict comparison can warn on legitimate duplicate declarations. Transparent newtype and nullable-pointer handling must stay aligned with layout guarantees.

## Test/Build Signals

Tests should cover same-symbol extern functions with matching and mismatching signatures, `#[link_name]`, transparent newtypes, `repr(C)` structs/enums, raw pointers, arrays, function pointers, recursive types, nullable pointer optimizations, and debug-assertion layout sanity checks.
