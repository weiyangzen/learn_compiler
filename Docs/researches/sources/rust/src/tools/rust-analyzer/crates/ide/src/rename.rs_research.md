# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/rename.rs

## Purpose

`rename.rs` implements the IDE rename front-end. It prepares rename ranges, validates new identifiers, delegates normal symbol renames to `ide_db::rename`, and handles IDE-specific transformations such as import alias fallback, file-rename updates, renaming parameters to `self`, renaming `self` to explicit parameters, call-site rewrites, raw identifiers, macro-origin ranges, and elided lifetimes.

## Important APIs/data structures

- `RenameConfig` controls path rendering preferences and whether conflicts are shown.
- `prepare_rename(db, position) -> RenameResult<RangeInfo<()>>` returns the exact source range a client should offer for rename.
- `rename(db, position, new_name, config) -> RenameResult<SourceChange>` performs the rename.
- `will_rename_file(db, file_id, new_name_stem, config) -> Option<SourceChange>` updates references when a module file is renamed.
- `find_definitions` resolves the rename target(s), including format-args template references and macro-generated suffix/prefix cases.
- `alias_fallback` creates local `use ... as new_name` edits when renaming a use-tree path segment should alias rather than rename the underlying item.
- `rename_to_self`, `rename_self_to_param`, `transform_assoc_fn_into_method_call`, and `transform_method_call_into_assoc_fn` implement method/associated-function conversions.
- `rename_elided_lifetime` changes `'_` into a named lifetime and inserts a generic lifetime parameter where needed.

## Control flow

`prepare_rename` parses the file, special-cases `'_`, resolves definitions with an underscore placeholder name, filters to definitions with rename ranges, normalizes lifetime ranges to omit the leading apostrophe, and requires all candidate ranges to agree.

`rename` attaches the file edition, classifies the requested new name as an identifier kind, handles elided lifetime renames early, resolves definitions, and checks whether a use-tree alias fallback applies. Alias fallback edits only the current use tree and separately renames remaining direct references in the current file. Normal renames iterate candidate definitions: local `self` conversions are handled in this file, while ordinary definitions call `def.rename` from `ide_db::rename`. The resulting `SourceChange` values are merged.

For self conversions, the code validates method/impl context and first-parameter rules, rewrites parameter syntax, rewrites all local usages, and transforms callers between `Type::function(receiver, ...)` and `receiver.function(...)` forms while preserving receiver borrow/deref adjustments where possible.

## Dependencies

- `hir` supplies semantic resolution, container metadata, type display, path finding, self parameter information, and call adjustments.
- `ide_db::rename` supplies identifier classification, rename definition policy, conflict errors, and source edits from references.
- `ide_db::source_change::SourceChangeBuilder` and `TextEdit` build file edits.
- `syntax` supplies AST nodes, constructors from `make`, ranges, precedence, and token kinds.
- `stdx::{always, never, format_to}` records invariants and builds strings.
- `itertools::Itertools` deduplicates resolved definitions.

## Integration points

This file is the bridge between LSP rename requests and the lower-level rename engine in `ide_db`. It also integrates with module/file renaming, source changes, format-string placeholder resolution, macro source mapping, path rendering preferences, and Rust-specific receiver syntax transformations.

## Risks

- Rename is high blast-radius: it edits multiple files, macro-mapped ranges, module paths, aliases, and call syntax.
- Alias renaming is explicitly unsupported in many cases; `alias_fallback` is a narrow workaround for use-tree references.
- Self conversion depends on type equality between the first parameter and impl self type, receiver adjustment analysis, and source availability.
- Transforming method/associated-function calls must preserve parentheses, borrows, derefs, commas, trait-vs-impl paths, and macro-mapped source ranges.
- Identifier classification must respect editions, raw identifiers, lifetimes, `_`, and `self`.
- `find_definitions` has special suffix/prefix handling for macro-generated names; overly broad matches could rename unintended generated symbols.
- Elided lifetime renaming mutates generic parameter lists and may need careful formatting expectations.

## Test/build signals

The in-file test module is extensive. It covers prepare-rename ranges, invalid identifiers, locals, params, fields and shorthand, modules and file-system edits, raw identifiers, aliases, enum variants, self-to-param and param-to-self conversions, caller rewrites, macros, conflict reporting, lifetimes including `impl use` bounds, generated suffix names, constructor locals, and elided lifetimes. The key validation signal is the `rename` test module in the `ide` crate, plus compilation against current `ide_db::rename` and HIR APIs.
