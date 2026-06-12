# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_enum_is_method.rs

## Purpose

This handler implements an assist that generates `is_<variant>` predicate methods for enum variants. It supports a single selected variant or multiple selected variants.

## Important APIs and Data Structures

- `generate_enum_is_method` is the assist entry point.
- `Method` stores the generated method name, variant name, and pattern suffix.
- `Method::new` maps unit, tuple, and record variants to `matches!` patterns.
- `build_fn_item` renders a method with rustdoc, `#[must_use]`, visibility copied from the enum, and a `matches!` body.

## Control Flow

The handler finds the variant at the cursor, collects all selected variants from the parent enum, and maps each selected variant to a `Method`. It computes target method names such as `is_minor` and uses `find_struct_impl` to reject generation if a matching method already exists. The assist then either appends methods to an existing inherent impl or inserts a new `impl Enum` block after the enum.

## Dependencies

The file depends on syntax AST APIs for enum variants and method construction, `stdx::to_lower_snake_case` for method names, and local utilities `find_struct_impl`, `generate_impl_with_item`, and `is_selected`. It uses `ide_db::assists::GroupLabel` to group enum method assists with related `as_` and `try_into_` assists.

## Integration Points

The assist is registered as `generate_enum_is_method` under the group label `"Generate an `is_`,`as_`, or `try_into_` for this enum variant"`. It reuses existing impl insertion behavior through `add_items` when an inherent impl is available, otherwise it generates a fresh impl with local utility helpers.

## Risks

The method body is rendered by formatting Rust source text and reparsing it. This is compact but means syntax correctness depends on generated identifiers and variant syntax. The assist only checks for method-name collisions through `find_struct_impl`; it does not reason about semantic equivalence of existing predicate methods with different names. Documentation text is formulaic and may be awkward for unusual enum names.

## Test and Build Signals

Tests cover unit, tuple, record variants, multiple selected variants, public enum visibility propagation, existing-method non-applicability, and generated documentation for the predicate method.
