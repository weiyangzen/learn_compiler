# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/annotations/fn_references.rs

## Purpose
This helper finds free functions and methods in one file for method-reference annotations while intentionally skipping test-related functions.

## Important APIs/Data Structures
- `find_all_methods(db, file_id)` returns `(full_range, optional_name_range)` pairs for non-test `ast::Fn` nodes.
- `method_range` casts syntax nodes to `ast::Fn` and filters with `test_related_attribute_syn`.

## Control Flow
The module parses the file through `Semantics::parse_guess_edition`, walks syntax descendants, applies `method_range`, and collects ranges. Each function contributes the whole function range plus the focused name range when a name exists.

## Dependencies
It depends on `hir::Semantics`, `ide_assists::utils::test_related_attribute_syn`, `ide_db::RootDatabase`, syntax AST casting, and `crate::FileId`.

## Integration Points
`annotations.rs` calls `find_all_methods` when `annotate_method_references` is enabled, then wraps each returned range as a lazy `HasReferences` annotation.

## Risks
This is syntax-based rather than HIR-definition-based, so it can find functions in places where a semantic walk might behave differently. Test skipping relies on `test_related_attribute_syn`, so changes in test attribute recognition alter annotation output.

## Test/Build Signals
The local tests cover private/public/generic functions, trait methods, and skipping `#[test]` functions both at top level and inside a `tests` module. Focused signal: `cargo test -p ide annotations::fn_references`.
