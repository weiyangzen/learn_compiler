# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/assist_config.rs

## Purpose
This file defines user/configuration inputs that alter assist behavior. It centralizes snippet permissions, filtering of allowed assist kinds, import/path preferences, term-search settings, expression-fill behavior, rename behavior, and several rust-analyzer assist feature toggles.

## Important APIs/Data Structures
`AssistConfig` is the primary structure. Key fields include `snippet_cap`, `allowed`, `insert_use`, `prefer_no_std`, `prefer_prelude`, `prefer_absolute`, `assist_emit_must_use`, `term_search_fuel`, `term_search_borrowck`, `code_action_grouping`, `expr_fill_default`, `prefer_self_ty`, and `show_rename_conflicts`. Methods derive `ImportPathConfig`, `FindPathConfig`, and `RenameConfig`.

## Control Flow
Assist code reads `AssistConfig` from `AssistContext`. `import_path_config` copies path-preference booleans into import insertion config. `find_path_config` adds an `allow_unstable` caller argument to the same preferences for HIR path lookup. `rename_config` maps the rename conflict display setting.

## Dependencies
The file depends on `hir::FindPathConfig`, `ide_db::SnippetCap`, import and rename configs, `ExprFillDefaultMode`, and local `AssistKind`.

## Integration Points
`AssistContext` stores a borrowed `AssistConfig`. Handlers use `snippet_cap` to decide whether placeholders/tabstops may be generated, `find_path_config` for qualified path construction, `expr_fill_default` for placeholder expressions, `prefer_self_ty` for match-arm paths, and `allowed` indirectly through `Assists`.

## Risks
`SnippetCap` is intentionally gated here: constructing snippets without checking it would violate client capability constraints. Path-preference fields must remain consistent between imports and HIR find-path behavior. New assist-level config fields need to be threaded through callers and default construction elsewhere in the crate.

## Test/Build Signals
There are no local tests. Build coverage validates that downstream config types stay in sync. Behavioral signals come from assist tests using custom `TEST_CONFIG` or snippet-cap-aware checks.
