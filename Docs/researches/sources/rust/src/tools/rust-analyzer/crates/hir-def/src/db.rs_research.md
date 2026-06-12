# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/db.rs

## Purpose

This file defines the `DefDatabase` Salsa query group for HIR definition and name-resolution data. It connects lower-level source and expansion databases to item trees, macro definitions, visibility, lang/notable trait data, no-std detection, and include macro discovery.

## Important APIs/Data Structures

- `DefDatabase` extends `ExpandDatabase` and `SourceDatabase`.
- `expand_proc_attr_macros` is an input controlling procedural attribute macro expansion during name resolution.
- `file_item_tree` computes an `ItemTree` for a `HirFileId` and crate.
- `macro_def` converts a resolved `MacroId` into `MacroDefId`.
- `assoc_visibility` resolves associated item visibility.
- `crate_notable_traits` returns notable traits for a crate.
- `crate_supports_no_std` reports whether a crate root has `#![no_std]`.
- `include_macro_invoc` returns include macro call IDs and their included file IDs.

## Control Flow

`include_macro_invoc` loads the crate def map, iterates all module scopes, visits recorded macro invocations, and keeps invocations whose location reports an include file id. The result is collected into an `Arc<[(MacroCallId, EditionedFileId)]>`.

`crate_supports_no_std` finds the root module id from the crate def map, queries its `AttrFlags`, and checks `IS_NO_STD`.

`macro_def` pattern matches `MacroId`. For `Macro2Id` and `MacroRulesId`, it looks up the location, wraps the AST id in `InFile`, converts the stored `MacroExpander` into the matching `MacroDefKind`, and copies flags such as `local_inner`, `allow_internal_unsafe`, and edition. For `ProcMacroId`, it produces `MacroDefKind::ProcMacro` from the proc macro location and marks local-inner/internal-unsafe as false.

## Dependencies

The file depends on Salsa query-group macros, `base_db::{Crate, SourceDatabase}`, `hir_expand` database and macro types, `triomphe::Arc`, crate-local item trees, name-resolution def maps, visibility queries, attr flags, and macro location types.

## Integration Points

- Most HIR definition code depends on `DefDatabase` as the common database trait.
- Macro expansion code calls `db.macro_def` to bridge name-resolution macro IDs into expansion-layer `MacroDefId`s.
- `attrs.rs` and `db.rs` interact through `AttrFlags` for crate-level no-std support.
- Consumers that need included files call `include_macro_invoc` rather than scanning modules themselves.
- `file_item_tree` is the query boundary between syntax/macro files and name-resolution item trees.

## Risks

- `macro_def` must preserve edition and macro flags exactly; wrong flags affect macro hygiene, `$crate`, local inner lookup, and unsafe handling.
- `include_macro_invoc` traverses all modules in a crate def map, so it depends on name resolution having complete macro invocation records.
- `crate_supports_no_std` only checks the root module's compact flags; if extra crate attrs fail parsing, no-std detection can fail.
- Query annotations such as `transparent` affect Salsa dependency behavior and should be changed carefully.

## Test/Build Signals

There are no local tests. Query signatures are build-checked across the crate. Behavior is validated indirectly through name-resolution, macro expansion, visibility, no-std, and include-macro tests.
