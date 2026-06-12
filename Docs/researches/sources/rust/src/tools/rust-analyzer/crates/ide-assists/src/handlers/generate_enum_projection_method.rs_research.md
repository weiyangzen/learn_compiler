# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_enum_projection_method.rs

## Purpose

This file implements enum projection assists for single-field variants: `generate_enum_try_into_method` creates consuming `try_into_<variant>` methods, and `generate_enum_as_method` creates borrowing `as_<variant>` methods.

## Important APIs and Data Structures

- `generate_enum_try_into_method` and `generate_enum_as_method` are the public entry points.
- `generate_enum_projection_method` contains the shared implementation.
- `ProjectionProps` parameterizes method prefix, self parameter, return type wrapper, success constructor, and failure expression.
- `Method` stores variant pattern syntax, projected field type, binding name, method name, and variant name.
- `Method::new` accepts only tuple or record variants with exactly one field.

## Control Flow

Each public assist supplies projection properties and delegates to the shared helper. The helper finds the selected enum variants, builds projection method metadata, rejects unit or multi-field variants, and checks for existing method names through `find_struct_impl`. The edit either appends the generated methods to an existing inherent impl or inserts a new impl block after the enum. Generated bodies use `if let Self::Variant(...) = self` and return `Ok`/`Err(self)` for consuming conversion or `Some`/`None` for borrowing projection.

## Dependencies

This file uses syntax AST editing, `stdx::to_lower_snake_case`, `itertools::collect_tuple`, and local utilities `find_struct_impl`, `generate_impl_with_item`, and `is_selected`. It reads `ctx.config.assist_emit_must_use` to optionally include `#[must_use]`.

## Integration Points

The assists are registered as `generate_enum_try_into_method` and `generate_enum_as_method`, both in the enum helper group label shared with `generate_enum_is_method`. The generated methods respect enum visibility and are inserted through the same impl-discovery path used by related enum assists.

## Risks

Only exactly one field is supported, so variants with multiple useful fields are intentionally excluded. The `as_` method returns `Option<&T>` and relies on match ergonomics for field bindings from `&self`. Generated code is built by source formatting and parsing, so correctness depends on field names and types rendering into valid method text. Existing-method checks are name based.

## Test and Build Signals

Tests cover tuple and record variants, multiple selections, already implemented methods, and non-applicability for unit or multi-field tuple/record variants for `try_into_`, plus tuple, multiple tuple, and record cases for `as_`.
