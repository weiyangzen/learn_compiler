# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/display.rs

## Purpose

This file implements `HirDisplay` for many high-level HIR code-model types. It renders functions, self parameters, ADTs, fields, enum variants, generic parameters, constants, statics, traits, type aliases, modules, crates, macros, trait refs, and trait predicates into Rust-like text for IDE features such as hover, completion detail, navigation, and diagnostics.

The implementation balances faithful syntax with compact IDE output. It can include container bounds, limit displayed entity bodies, omit verbose type parameter bounds, and create location links through the formatter.

## Important APIs/Data Structures

- `impl HirDisplay for Function` handles normal functions and builtin derive impl methods.
- `write_builtin_derive_impl_method` renders generated derive methods, optionally including the generated impl context and bounds.
- `write_function` renders function modifiers, ABI, name, generics, parameters, return type, varargs, and where clause.
- `write_impl_header`, `write_trait_header`, `write_generic_params`, `write_generic_args`, `write_generic_params_or_args`, `write_where_clause`, and `write_where_predicates` are formatting helpers.
- `write_fields` and `write_variants` render ADT bodies with entity limits and elision comments.
- `has_disaplayable_predicates` filters out predicates that should not be shown independently, especially unnamed type parameter targets used by argument-position impl trait.
- `HirDisplay` impls for wrappers delegate to either type-level display or signature data from `hir_def`.

The code relies on `HirFormatter` options such as `show_container_bounds`, `entity_limit`, `omit_verbose_types`, `edition`, and location link methods.

## Control Flow

Function display first distinguishes normal functions from builtin derive methods. For normal functions, it may render the containing trait or impl header if container bounds are requested. It then writes the function signature and appends container where predicates if needed.

`write_function` reads `FunctionSignature`, writes visibility relative to the relevant module, emits modifiers (`default`, `const`, `async`, `gen`, unsafe, extern ABI), writes name and generic parameters, then renders parameters. It obtains parameter patterns from the body pretty-printer rather than using only signature type refs. Async and gen return types are unwrapped from an `impl Trait` future/generator-style type to show the user-facing return type.

ADT display dispatches by struct, enum, or union. Tuple structs render field types inline. Record structs, unions, traits, and enums render bodies only when `entity_limit` is set, truncating with comments when necessary. Generic parameters and where predicates are rendered from `GenericParams` and `ExpressionStore`.

Trait and type alias display use signature data, bounds, generic parameters, and where clauses. Modules and crates display as `mod` or `extern crate`, while macros display their macro kind plus name.

## Dependencies

This file depends on `hir_def` for IDs, builtin derive metadata, signatures, generic parameter data, where predicates, field shapes, extern ABI, and type refs. It depends on `hir_ty::display` for the `HirDisplay` trait, formatter, result type, type/bound formatting helpers, and visibility formatting. It also depends on `hir_ty::GenericPredicates` and next-solver clause representations for type parameter bound display.

Within the `hir` crate, it depends on nearly all public wrapper types: ADTs, functions, associated items, crates, fields, generic params, impls, modules, traits, type aliases, type wrappers, and visibility/association helper traits.

## Integration Points

This module is the high-level display implementation layer for HIR. It integrates with signature queries such as `FunctionSignature::of`, `Struct`/`Enum`/`Union` field APIs, `GenericParams::with_store`, `GenericPredicates::query_all`, builtin derive predicate generation, and `Body::pretty_print_pat`.

It uses the formatter's link support around ADT and trait names for builtin derive rendering. It also respects formatter policies such as container-bound display and entity limits, allowing callers to choose between compact and richer output.

## Risks

Function return type display for async and gen functions uses a brittle pattern match into the lowered `impl Trait` return type and contains a comment calling it an ugly workaround. Changes to lowered async/gen signature shape can break or degrade this display.

The file has a FIXME noting that `is_unsafe_to_call` may show `unsafe` for functions made conditionally unsafe by `#[target_feature]`, even if the function is not syntactically unsafe. Trait alias rendering is also noted as needing special handling for an equal sign.

The helper name `has_disaplayable_predicates` contains a typo but is internal. More importantly, predicate filtering and merging are presentation-sensitive; subtle changes can hide or duplicate bounds in hover output.

## Test/Build Signals

There are no inline tests. Build signals come from trait impl coverage and exhaustive matching over wrapper enums, `StructKind`, field shapes, builtin derive methods, and type parameter provenance.

User-visible validation likely comes from hover/display snapshot tests elsewhere. Important behavior to test includes async return display, container bounds, entity truncation, impl-trait parameter display, where predicate merging, tuple/record ADT formatting, builtin derive method output, and visibility handling for block-local impls hoisted to nearest non-block modules.
