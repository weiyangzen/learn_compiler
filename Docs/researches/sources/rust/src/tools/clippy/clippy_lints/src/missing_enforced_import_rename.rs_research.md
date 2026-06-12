# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_enforced_import_rename.rs

## Purpose
Implements `MISSING_ENFORCED_IMPORT_RENAMES`, enforcing configured import aliases from `clippy.toml`.

## Important APIs/Data Structures
`ImportRename` stores a `DefIdMap<Symbol>` from resolved definitions to required rename symbols. `new` resolves configured paths through `lookup_path_str` over `PathNS::Arbitrary`.

## Control Flow
`check_item` inspects single `use` items. For each resolved item, if a required rename exists, it extracts the import source without the semicolon. Existing aliases matching the configured name or `_` are accepted; missing or wrong aliases produce a machine-applicable rewrite of the import segment.

## Dependencies
Uses Clippy config, path lookup utilities, source text extraction, HIR `UseKind`, rustc resolution, `TyCtxt`, and diagnostics.

## Integration Points
Constructed with `TyCtxt` and `Conf`; registered via `impl_lint_pass!` as a late item lint. It only triggers when config entries resolve.

## Risks
String splitting on `" as "` is source-text based and can be sensitive to formatting or comments. Nested/group imports are mostly avoided by focusing on `UseKind::Single`.

## Test/Build Signals
Tests should cover missing aliases, correct aliases, wrong aliases, `as _`, unresolved config paths, value/type/macro namespaces, nested imports, semicolon handling, and formatting with whitespace.
