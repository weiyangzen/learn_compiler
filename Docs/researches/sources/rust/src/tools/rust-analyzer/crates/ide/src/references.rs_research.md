# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/references.rs

## Purpose

`references.rs` implements "find all references" for the IDE. It resolves the symbol or control-flow construct at a cursor position, searches usage indexes, groups references by file, reports declaration metadata, and handles special cases such as constructors, doc comments, macro expansions, format-string arguments, lifetimes, and related branch/exit highlighting.

## Important APIs/data structures

- `ReferenceSearchResult { declaration, references }` is the main result object.
- `Declaration { nav, is_mut }` stores the declaration navigation target and mutability for local variables.
- `FindAllRefsConfig` controls search scope, fixture mapping, import exclusion, and test exclusion.
- `find_all_refs(sema, position, config) -> Option<Vec<ReferenceSearchResult>>` is the production entry point.
- `find_defs(sema, syntax, offset) -> Option<Vec<Definition>>` classifies the symbol at a position.
- `retain_adt_literal_usages`, `name_for_constructor_search`, `is_enum_lit_name_ref`, and `is_lit_name_ref` implement constructor-only reference filtering.
- `handle_control_flow_keywords` maps keywords and branch arrows to related highlight ranges.

## Control flow

`find_all_refs` builds a closure that searches usages for a resolved `Definition`. The closure configures categories, optionally excludes imports/tests/library files, includes self references, filters constructor literal usages when requested, deduplicates ranges, and creates an optional `Declaration` via `NavigationTarget`/`TryToNav`. Macro definition-site navigation can add an extra reference range.

Before normal symbol resolution, the function handles control-flow keywords and rust-analyzer fixture strings. Constructor search checks whether the cursor is on structural constructor tokens such as `{`, `(`, or `;` in ADT definitions; when so, it classifies the ADT name and returns only literal/constructor usages. Otherwise it calls `find_defs`, maps every resolved definition through the search closure, and returns one result per definition.

`find_defs` handles doc comment links, identifier-like tokens, format-args template references, macro descent, name/name-ref/lifetime classification, field shorthand, extern crate shorthand, and const references.

## Dependencies

- `hir::Semantics` and `PathResolution` provide semantic resolution.
- `ide_db::search::{SearchScope, UsageSearchResult, ReferenceCategory}` provides indexed usage searching and categorization.
- `ide_db::defs::{Definition, NameClass, NameRefClass}` classifies syntax names into semantic definitions.
- `NavigationTarget` and `TryToNav` provide declaration locations.
- `highlight_related` supplies control-flow and branch related ranges.
- `doc_links::token_as_doc_comment` resolves documentation links.
- `nohash_hasher::IntMap` stores per-file references efficiently.
- Fixture support uses `Analysis::from_ra_fixture` and `UpmapFromRaFixture`.

## Integration points

This is a central IDE feature used by LSP "references" requests and by features that need definition lookup at a position. It integrates with navigation targets, syntax highlighting categories, fixture analysis, macro source mapping, library/source-root classification, and the search index exposed by `ide_db`.

## Risks

- Reference precision depends on correct name classification and macro descent; unresolved or ambiguous syntax can produce no result or multiple results.
- Constructor-only filtering is syntactic and must stay aligned with Rust literal forms for structs, unions, enums, and variants.
- Library reference exclusion depends on source-root classification and can hide relevant dependency references for local searches.
- The declaration path can add macro definition-site references, so clients must tolerate declaration-related ranges mixed into reference results.
- Control-flow keyword handling returns reference-like ranges without a declaration, which differs from normal symbol results.
- Fixture-string recursion maps offsets down and back up; mistakes there can produce bad ranges in tests.

## Test/build signals

The file has broad in-file tests covering import/test filters, constructors for structs/unions/enums/variants, locals, comments, parameters, fields, impl items, modules, scoped searches, macros, read/write categories, self references, branch and exit highlighting, lifetimes, labels, const params, traits, primitive types, transitive references, declarative macros, async/yield points, and pattern cases. The strongest validation signal is running the `references` test module in the `ide` crate.
