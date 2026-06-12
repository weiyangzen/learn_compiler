# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_enum_variant.rs

## Purpose

This handler implements `generate_enum_variant`, an assist that adds a missing variant to an existing enum when the user writes an unresolved enum-qualified path such as `Enum::NewVariant`.

## Important APIs and Data Structures

- `generate_enum_variant` is the assist entry point.
- `PathParent` classifies the unresolved path context as a path expression, record expression, path pattern, or use tree.
- `PathParent::make_field_list` derives tuple or record fields for the new variant from call arguments or record expression fields.
- `expr_ty` asks semantic analysis for expression types and renders them as source-code types in the enum's module scope.
- `name_from_field` and `name_from_field_shorthand` determine record-field names.

## Control Flow

The handler finds an `ast::Path` at the cursor and ensures it has a supported parent. It rejects paths that already resolve and names starting with lowercase letters. It resolves the path qualifier to a HIR enum, locates the enum's original AST node and file, and registers an edit there. During the edit, it builds a new `ast::Variant` with optional tuple or record fields inferred from the use site and appends it to the enum's variant list.

## Dependencies

The file depends on HIR source mapping (`HasSource`, `InRealFile`), type display (`HirDisplay`), semantic path resolution, syntax factory APIs, and assist infrastructure. The `match_ast!` macro is used to classify syntax parents.

## Integration Points

The assist can edit the enum in another file by using the HIR source location and original file id. It integrates with rust-analyzer path resolution so it only fires when the qualifier is a known enum and the variant itself is unresolved. Generated fields use the semantic scope of the call site to infer and render types.

## Risks

Type inference can fail, in which case the assist uses `_` placeholders. For record shorthand without a resolvable path expression, field names fall back to `"unknown"`. The assist intentionally does not apply to type paths, and it avoids lowercase names to reduce false positives for associated functions. Cross-file edits depend on HIR source mapping being available for the enum.

## Test and Build Signals

Tests cover empty and non-empty enums, different-file edits, lowercase and existing-variant non-applicability, indentation, tuple-style variants from call arguments, record-style variants from record expressions, shorthand fields, use trees, path patterns, and non-applicability in an impl path type.
