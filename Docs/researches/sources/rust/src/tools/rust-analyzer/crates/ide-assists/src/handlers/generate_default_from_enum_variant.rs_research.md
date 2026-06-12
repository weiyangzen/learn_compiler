# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_default_from_enum_variant.rs

## Purpose

This handler implements the `generate_default_from_enum_variant` generate assist. It creates an `impl Default for Enum` block whose `default` function returns the selected unit variant.

## Important APIs and Data Structures

- `generate_default_from_enum_variant(acc, ctx)` is the assist entry point.
- `ast::Variant` and `ast::Enum` provide variant and enum names and variant kind.
- `existing_default_impl` uses HIR and `FamousDefs` to check whether the enum type already implements `core::default::Default`.

## Control Flow

The handler finds a variant at the cursor, gets the variant and enum names, rejects non-unit variants, and verifies the selection is contained inside the variant range so multi-variant selections are not accepted. It then checks semantic trait implementation state for an existing `Default` impl.

If applicable, it registers a generate assist over the variant range. The edit inserts a formatted `impl Default for Enum { fn default() -> Self { Self::Variant } }` string immediately after the enum syntax range.

## Dependencies

The handler depends on syntax AST lookup for enum/variant information and HIR famous-def lookup for `Default`. It uses direct string insertion rather than `SyntaxFactory` for the generated impl.

## Integration Points

The assist is registered as `AssistId::generate("generate_default_from_enum_variant")`. It relies on minicore/default availability in tests so `FamousDefs(...).core_default_Default()` can resolve.

## Risks

The generated impl does not copy generics or where clauses from generic enums, so this assist is primarily safe for simple enums as implemented. Direct string insertion may not preserve indentation in nested contexts. Existing-impl detection depends on the `Default` lang item/famous def being available.

## Test and Build Signals

Tests cover basic variant default generation, selected variant ranges, rejecting multi-variant selections, rejecting existing `Default` implementations, rejecting non-unit variants, and one-line one-variant enums. `cov_mark` checks cover existing impl and non-unit variant paths.
