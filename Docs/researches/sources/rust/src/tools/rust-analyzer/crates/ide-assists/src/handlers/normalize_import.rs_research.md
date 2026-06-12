# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/normalize_import.rs

## Purpose
Implements `normalize_import`, an import refactor that canonicalizes a `use` item by normalizing nesting, ordering, and merge structure according to the configured import granularity.

## Important APIs/data structures
- `normalize_import(acc, ctx)` is the assist entry point.
- `ast::Use` is the target syntax node.
- `try_normalize_import` from `ide_db::imports::merge_imports` performs the actual import-tree transformation.
- `ctx.config.insert_use.granularity` controls output shape and is converted for the import helper.
- `builder.replace_ast` replaces the old use item with the normalized AST.

## Control flow
1. If selection is empty, finds the `ast::Use` at the cursor.
2. If selection is non-empty, walks ancestors from the covering element to find a containing `ast::Use`.
3. Calls `try_normalize_import` with current granularity and returns `None` if no normalized change is available.
4. Registers a rewrite assist targeting the full use item.
5. Replaces the original use AST with the normalized one.

## Dependencies
- Delegates normalization semantics to `ide_db::imports::merge_imports`.
- Depends on assist config for import granularity, including import-one behavior in tests.
- Uses syntax AST replacement rather than raw text manipulation.

## Integration points
- Registered as `AssistId::refactor_rewrite("normalize_import")`.
- Shares behavior with rust-analyzer import insertion and merge logic through common ide-db helpers.
- Test helpers exercise both normal and "import one" configuration modes.

## Risks
- Correctness mostly resides in `try_normalize_import`; this handler must pass the right target use and granularity.
- Some syntactically redundant braces cannot be removed safely because Rust name resolution may change, and the helper may reject those cases.
- Selection behavior must avoid normalizing unrelated use items when a larger range is selected.

## Test/build signals
- Tests cover ordering, redundant braces, nested merges, self imports, globs, aliases, raw identifiers, selection variants, and not-applicable cases.
- Uses `check_assist_import_one` and `check_assist_not_applicable_for_import_one` to validate configuration-dependent output.
