# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_module.rs

## Purpose

This file implements the `extract_module` assist. It moves a selected item or group of child items into a new `mod modname { ... }`, adjusts visibility of moved items, rewrites references outside the selection to use `modname::...`, and resolves imports needed inside and outside the new module. It also handles selections inside impl blocks by generating the new module outside the impl, since modules cannot be declared inside impl bodies.

## Important APIs and Data Structures

The entry point is `pub(crate) fn extract_module`. The local `Module` struct stores the generated module name plus selected body items and selected use items separately. Keeping use items separate is important when reconstructing impl selections inside a generated module.

Selection helpers are `extract_single_target` and `extract_child_target`. Module rendering is handled by `generate_module_def`, with `make_use_stmt_of_node_with_super` creating `use super::Name;` imports when moved code needs parent items.

The main semantic methods on `Module` are `get_usages_and_record_fields`, `expand_and_group_usages_file_wise`, `change_visibility`, `resolve_imports`, `process_def_in_sel`, and `process_use_stmt_for_import_resolve`. Supporting helpers include `check_def_in_mod_and_out_sel`, `get_replacements_for_visibility_change`, `get_use_tree_paths_from_path`, `check_intersection_and_push`, `add_change_vis`, and `indent_range_before_given_node`.

## Control Flow

The assist requires a non-empty selection. It determines whether the covering syntax is a single item or a parent containing selected child items, then partitions selected use items from body items. Empty body selections are rejected. It records indentation and detects when the selection is inside an impl block; in that case it tracks the containing impl and child count so it can remove either selected assoc items or the whole impl if it would become empty.

Inside the edit closure, it first gathers usages of moved definitions and record fields. For moved functions, ADTs, type aliases, consts, statics, and macros, usages outside the selected range are rewritten to `modname::Name`, grouped by file. Use statements selected from the original module may be cloned and rewritten for insertion after the selection.

Next, `resolve_imports` scans names and name refs inside moved body items, classifies definitions, determines whether each dependency is used inside and/or outside the selection, and inserts imports into the new module when needed. `change_visibility` then adds `pub(crate)` to moved private items and struct/union fields that must remain usable after the move, while preserving existing visibility and avoiding trait impl associated item visibility changes.

Finally, the module definition is generated and indented. For impl selections, selected assoc items are removed from the original impl or the whole impl is deleted if empty, and the generated module is inserted after the impl. Otherwise, import paths outside the selected module range are deleted when no longer needed, and the selected range is replaced by the new module text.

## Dependencies

The implementation depends on HIR source mapping (`HasSource`, `ModuleSource`), IDE definitions and classification (`Definition`, `NameClass`, `NameRefClass`), usage search (`FileReference`, `SearchScope`), rust-analyzer syntax editing utilities (`make`, `ted`, `AstNodeEdit`, `IndentLevel`), text range primitives, and `range_to_remove` from `remove_unused_param` for deleting individual use-tree paths.

It uses `FxHashMap` and `FxHashSet` to group edits and de-duplicate nodes, `itertools` for collection helpers, and `SmallVec` to efficiently merge intersecting import-removal ranges.

## Integration Points

The assist can rewrite references across files because `Definition::usages(...).all()` returns usage groups by file and the builder switches edit targets per file. It integrates with semantic classification of both definitions and references to decide which imports should move into the new module.

It also integrates with visibility rules at the syntax level by inserting `pub(crate)` before the first meaningful token after comments, doc comments, attributes, and whitespace. Impl-block extraction preserves the impl by reconstructing it inside the new module and adding an import for the impl self type.

## Risks

Import resolution is complex and syntax-sensitive. It reconstructs paths from use-tree ancestors, conditionally prefixes `super`, and deletes old use-tree ranges that may include adjacent commas. `check_intersection_and_push` mitigates overlapping deletion ranges, but grouped-use edge cases remain a likely regression area.

Definition-in-module checks rely on source mapping and current-file comparisons. Macro-generated or out-of-file definitions may not always fit the assumptions. `node_set` de-duplicates by node string, which could skip repeated names that resolve differently in unusual scopes. The generated module name is fixed as `modname`, so name collisions are not handled in this file.

Visibility changes are broad for moved private items and fields; trait impl associated items are intentionally skipped, while inherent impl items may become `pub(crate)`. The comments note multi-step behavior, and the order of edits matters because the same selected region can involve reference rewrites, import movement, visibility insertion, and deletion.

## Test and Build Signals

Tests cover no-selection rejection, basic function/item extraction, ADTs and impls, imports used only inside selection, imports used both inside and outside, same-module versus other-module dependencies, trait bounds, modules, multi-file references, macro rules, trait impl visibility preservation, extraction from inside impl blocks, empty-impl removal, overlapping import path deletion, attributes/doc comments, and partial module selection.

Build health depends on exact text rewrites through the assist test harness. The most important regression signals are import deletion/creation, `pub(crate)` placement around attributes/comments, cross-file reference edits, and impl-block extraction placement.
