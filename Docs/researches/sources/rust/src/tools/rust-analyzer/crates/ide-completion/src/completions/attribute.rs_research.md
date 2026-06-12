# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/attribute.rs

## Purpose
This module completes built-in attributes, derive helpers, attribute macros, modules in attribute paths, and argument lists for selected known attributes.

## Important APIs/data structures
- `complete_known_attribute_input` dispatches inside `repr`, `feature`, lint-level attributes, `macro_use`, and `diagnostic::on_unimplemented`.
- `complete_attribute_path` completes attribute paths and derive helper attributes.
- `AttrCompletion` stores label, lookup key, snippet, qualifiers, and inner-attribute preference.
- `attrs!` builds per-syntax-kind attribute name lists.
- `KIND_TO_ATTRIBUTES`, `EXPR_ATTRIBUTES`, and sorted `ATTRIBUTES` are static metadata tables.
- `parse_comma_sep_expr` parses token tree contents into expressions for argument completers.

## Control flow
Input completion parses the attribute path segments and token tree, then calls a specialized submodule based on the attribute name. Path completion first adds derive helper attributes, then handles qualified module paths, absolute paths, and unqualified scope names. It chooses applicable built-in attributes from the annotated syntax kind, adjusts labels/snippets for partially typed qualifiers like `diagnostic::`, applies inner-attribute preference, and inserts snippets when supported.

## Dependencies
The module depends on `ide_db` maps and token-tree path parsing, `syntax` AST and syntax kinds, `itertools`, HIR module/macro resolution from the completion context, and sibling submodules `cfg`, `derive`, `diagnostic`, `feature`, `lint`, `macro_use`, and `repr`.

## Integration points
`completions.rs` routes `PathKind::Attr` and `PathKind::Derive` here. The module contributes built-in metadata and delegates specific argument completions to submodules used by known-attribute-input completion.

## Risks
The static built-in attribute table must remain sorted because lookup uses binary search and an inline test enforces ordering. Applicability depends on syntax kinds, so new Rust attribute targets need metadata updates. Qualifier reconstruction can produce confusing labels if partially typed qualifiers and `AttrCompletion::qualifiers` diverge.

## Test/build signals
The inline `attributes_are_sorted` test validates sorted metadata. Broader behavior depends on completion tests for attributes, derives, and known attribute inputs.
