# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_fn_type_alias.rs

## Purpose

This file implements assists that generate a function pointer type alias from an existing function signature. It offers two variants: one preserving named parameters and one using unnamed parameters.

## Important APIs and Data Structures

- `generate_fn_type_alias` is the assist entry point.
- `ParamStyle` has `Named` and `Unnamed` variants, each with its own assist id and label.
- The handler extracts `ast::Fn`, its parameter list, generic params, safety, ABI, and return type.
- `Either<ast::Trait, ast::Impl>` identifies an enclosing associated-item owner so the alias can be inserted before the trait or impl rather than inside it.

## Control Flow

The handler finds the function name under the cursor and its parent function. It determines the insertion node: the function itself for free functions, or the containing trait/impl for associated functions because type aliases in impls/traits are not supported by this assist's output model. It registers two grouped assists. Each assist builds a type alias named `<FunctionNameInCamelCase>Fn`, translates `self` into an explicit first parameter when possible, maps regular params either as named params or type-only params, preserves generic params, unsafe, extern ABI, and return type, then inserts the alias before the insertion node.

## Dependencies

The file uses syntax AST construction and editing, `stdx::to_camel_case`, `either::Either`, and assist grouping from `ide_db::assists`. It also uses semantic `type_of_self` for receiver type reconstruction.

## Integration Points

The assists are registered as `generate_fn_type_alias_named` and `generate_fn_type_alias_unnamed` under the group label `"Generate a type alias for function..."`. Snippet support, when available, places a placeholder on the generated alias name.

## Risks

Receiver handling only reconstructs self types when semantic information can identify an ADT after stripping references. More complex receiver types may be omitted or simplified. Where clauses are not copied; only the generic parameter list is preserved. Because insertion is before an enclosing impl or trait, large associated contexts can move the alias farther from the method than users might expect, but it avoids invalid associated type alias insertion.

## Test and Build Signals

Tests cover named and unnamed aliases, unsafe functions, extern functions with ABI, generic functions with bounds, complex parameter types, and associated methods with `&mut self`.
