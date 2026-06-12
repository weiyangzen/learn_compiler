# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_editor/edits.rs

## Purpose
Provides AST-specific editing helpers on top of `SyntaxEditor` for common source transformations.

## Important APIs/data structures
`GetOrCreateWhereClause` is implemented for functions, impls, traits, type aliases, structs, and enums. Other APIs include `SyntaxEditor::add_generic_param`, `AssocItemList::add_items`, record field-list `add_fields`, `Impl::get_or_create_assoc_item_list_with_editor`, `VariantList::add_variant`, `Fn::replace_or_insert_body`, and `Removable` implementations for type bounds and uses.

## Control flow
Helpers inspect existing AST structure, choose insertion positions, manufacture syntax with `SyntaxFactory` or `ast::make`, insert commas/whitespace/newlines, and record editor changes. Some helpers normalize whitespace between braces before insertion.

## Dependencies
Uses `SyntaxEditor`, `Position`, syntax kinds/tokens, AST traits, `IndentLevel`, `make`, `SyntaxFactory`, and `algo::neighbor`.

## Integration points
Assists and refactors can call these helpers instead of manually manipulating tokens. Actual mutation happens later through `SyntaxEditor::finish`.

## Risks
The helpers handle punctuation and first-line indentation but not full formatting. Incomplete syntax often falls back to appending at the last child. Use-tree removal is sensitive to sibling separator layout.

## Test/build signals
Local tests cover enum variant insertion for empty/non-empty enums and tuple/record variants.
