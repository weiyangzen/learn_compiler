# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/attrs/docs.rs

## Purpose

This file extracts documentation text from doc comments and `#[doc = "..."]` attributes while preserving enough source mapping for IDE features such as link resolution and highlight injection. It also supports cfg-aware doc collection, outline-module documentation merging, inner-doc tracking, indentation normalization, and limited expansion of macro-produced doc strings.

## Important APIs/Data Structures

- `Docs` stores the concatenated documentation string, per-line source map, optional outline-module split, inline file id, synthetic prefix length, and inner-doc offsets.
- `DocsSourceMapLine` maps a documentation string offset to an optional AST offset. Macro-expanded doc strings use `None` because they cannot be faithfully mapped back.
- `IsInnerDoc` distinguishes inner and outer documentation for mapped ranges.
- Public methods on `Docs` include `docs`, `into_docs`, `find_ast_range`, `shift_by`, `prepend_str`, `append_str`, and `append`.
- `extract_docs` is the crate-visible entry point used by `attrs.rs`.
- `DocMacroExpander` and `DocExprSourceCtx` carry database, resolver, span, file, AST id map, and recursion state for `#[doc = macro!()]` expansion.

## Control Flow

`extract_docs` initializes an empty `Docs`, then optionally collects documentation from an outline `mod foo;` declaration before collecting inline outer docs and inner docs. Collection uses `extend_with_attrs`, which wraps `expand_cfg_attr_with_doc_comments` over `AttrDocCommentIter` and filters inner versus outer placement.

Doc comments call `extend_with_doc_comment`, string-valued `#[doc = "..."]` calls `extend_with_doc_attr`, and macro-valued doc attributes enter `expand_doc_expr_via_macro_pipeline`. Macro expansion resolves the macro path through the caller-provided `Resolver`, creates a macro call id with `macro_call_as_call_id`, parses the expansion as an expression, and recursively extracts a string literal. Expanded strings are inserted as unmapped source-map lines.

After collection, `remove_indent` strips the minimum non-empty indentation from all newly collected lines, updates string and AST offsets, adjusts inner-doc starts, and uses a guard to clear the docs on panic to avoid leaving invalid UTF-8 after unsafe byte movement. The trailing newline is removed, vectors are shrunk, and empty docs return `None`.

`find_ast_range` reverses an offset range in `Docs::docs` to an `InFile<TextRange>` when the range falls after any synthetic prefix, stays within a single outline or inline segment, maps to a single source-map line, and is not from macro-expanded text.

## Dependencies

The module uses `hir_expand` for `InFile`, `HirFileId`, `AstId`, `ExpandTo`, `ModPath`, `SpanMap`, and cfg-aware doc iteration. It depends on `syntax::ast` doc comment and string APIs, `tt::TextRange/TextSize`, `span::AstIdMap`, crate-local `macro_call_as_call_id`, `MacroSubNs`, `Resolver`, and `DefDatabase` macro expansion queries.

## Integration Points

- `attrs.rs` calls `extract_docs` from `AttrFlags::docs` and `field_docs`, passing owner-specific source nodes, outline module declarations, resolver factories, and crate cfg options.
- IDE consumers use `Docs::find_ast_range` to map rendered documentation ranges back to source files.
- Macro-produced doc strings integrate with the same macro expansion pipeline used elsewhere through `macro_call_as_call_id` and `parse_macro_expansion`.
- `Docs::append`, `prepend_str`, and `shift_by` allow downstream consumers to compose docs while keeping offset accounting.

## Risks

- Macro-expanded docs are intentionally unmapped; callers must handle `find_ast_range` returning `None`.
- `remove_indent` uses unsafe byte copying and relies on the guard for panic safety; offset arithmetic bugs can corrupt mapping or clear the docs.
- `find_ast_range` only maps ranges within one source-map line and one outline/inline segment, so multi-line or cross-segment selections cannot be resolved.
- Escaped string values have a FIXME for source mapping, so mapped offsets can be imprecise for escaped doc attributes.
- Recursive macro expansion is bounded by the crate recursion limit, but failed or malformed macro expansion silently drops that doc contribution.

## Test/Build Signals

The local `docs` test constructs a `Docs` value, appends outer and inner strings, verifies indentation removal and source maps, tests append/prepend behavior, and checks `find_ast_range` for prefix, line, and inner-doc cases. Macro doc expansion and cfg filtering are likely covered indirectly by higher-level rust-analyzer documentation tests.
