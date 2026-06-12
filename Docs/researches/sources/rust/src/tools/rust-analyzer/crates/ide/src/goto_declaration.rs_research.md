# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/goto_declaration.rs

## Purpose

This file implements the IDE "Go to Declaration" feature. It is closely related to "Go to Definition" but intentionally prefers declaration sites for outline modules, trait-associated items, pattern field shorthands, and `extern crate` shorthand cases.

## Important APIs/Data Structures

The main API is `pub(crate) fn goto_declaration(db, position, config) -> Option<RangeInfo<Vec<NavigationTarget>>>`. Inputs are `RootDatabase`, `FilePosition`, and `GotoDefinitionConfig`; output uses `RangeInfo` to pair the source token range with navigation targets.

Key data structures come from `ide_db::defs`: `Definition`, `NameClass`, and `NameRefClass`. Navigation is represented by `NavigationTarget`, with conversions supplied by `TryToNav` and `NavigationTarget::from_module_to_decl`.

## Control Flow

The function parses the current file, selects an identifier-like token at the cursor, records its range, and descends into macro expansions without opaque expansions. For each descended token, it classifies the parent as either `ast::NameRef` or `ast::Name`.

Name references and names are mapped to definitions or special shorthand navigation. Modules are immediately converted to declaration navigation. Extern crate declarations also navigate directly. Consts, type aliases, and functions are checked as associated items; if they implement a trait item, the code finds the matching item in the trait declaration by name and navigates there. If no declaration-specific result is found, the implementation falls back to `goto_definition`.

## Dependencies

This file depends on HIR semantics (`hir::Semantics`, `AsAssocItem`) for classification and trait-associated item lookup. It depends on `ide_db` definition classifiers and on the sibling `goto_definition` implementation for fallback behavior. It also uses syntax AST casts and token kinds for cursor token selection.

## Integration Points

The function is part of the IDE navigation surface and returns the same `NavigationTarget` shape as other goto features. Its fallback to `goto_definition` keeps behavior complete for cases without a distinct declaration concept. It reuses `GotoDefinitionConfig`, so fixture-based navigation inside string fixtures remains aligned with definition navigation.

## Risks

The behavior depends on precise classification of `NameClass` and `NameRefClass`. Trait-associated item handling matches by name and item container, so overloaded or ambiguous associated items could expose semantic edge cases. The fallback means some bugs may appear as "definition" behavior rather than empty results, which is good for users but can hide declaration-specific misses.

## Test/Build Signals

The embedded tests cover outline and inline modules, fallback to definition, trait-associated constants with and without impl items, shorthand pattern and constructor fields, and renamed or unrenamed `extern crate` declarations. Tests normalize and compare exact `FileRange` targets, which provides strong coverage for declaration-vs-definition distinctions.
