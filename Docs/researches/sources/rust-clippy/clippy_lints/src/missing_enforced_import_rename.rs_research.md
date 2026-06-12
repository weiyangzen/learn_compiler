# Research: sources/rust-clippy/clippy_lints/src/missing_enforced_import_rename.rs

## Purpose
Implements `MISSING_ENFORCED_IMPORT_RENAMES`, enforcing project-configured aliases for imported items declared in `clippy.toml` under `enforced-import-renames`.

## Important APIs/Data Structures
`ImportRename` stores `renames: DefIdMap<Symbol>`, mapping resolved item definition IDs to required alias symbols. `new` resolves configured path strings with `lookup_path_str`.

## Control Flow
During construction, each configured path is resolved in arbitrary namespace and inserted into the map with its required rename. `check_item` filters to single `use` items, examines all namespace resolutions in `path.res.present_items()`, and if a resolved definition has a required alias, it reads the import source without a trailing semicolon. It accepts imports already renamed to the configured name or `_`; otherwise it suggests `import as RequiredName`.

## Dependencies
The lint depends on Clippy configuration, path lookup utilities, rustc HIR use items, source text extraction, and `DefIdMap`.

## Integration Points
It is constructed with `TyCtxt` plus `Conf` and registered with `impl_lint_pass!`. The lint only triggers when configuration resolves to actual definitions.

## Risks
Source-based parsing with `split_once(" as ")` can be brittle for unusual formatting or nested imports. It only handles `UseKind::Single`, so glob or nested imports have limited coverage. Path resolution failures silently mean no lint for that configured rule.

## Test/Build Signals
Tests should cover configured paths, already-correct aliases, `_` aliases, incorrect aliases, missing aliases, type/value/macro namespace imports, nested imports, semicolon handling, and unresolved config paths.
