# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/search.rs

## Purpose

`search.rs` implements rust-analyzer's find-usages pipeline for definitions. It combines a fast textual prefilter over likely files with semantic verification through name/lifetime resolution, producing references grouped by original file and annotated with categories such as reads, writes, imports, and tests.

## Important APIs and Data Structures

`UsageSearchResult` stores `FxHashMap<EditionedFileId, Vec<FileReference>>` and exposes emptiness, length, iteration, and flattened `FileRange` views. `FileReference` records the original text range, a `FileReferenceNode`, and a `ReferenceCategory`. `FileReferenceNode` covers `ast::Name`, `ast::NameRef`, `ast::Lifetime`, and format-string entries. `ReferenceCategory` is a bitflag set for `WRITE`, `READ`, `IMPORT`, and `TEST`.

`SearchScope` maps editioned files to optional text ranges and has constructors for whole crate graphs, reverse dependencies, a crate, module subtrees, one file, file ranges, and file slices. `Definition::search_scope` is the main visibility-aware scope resolver. `Definition::usages` creates a `FindUsages` builder, which supports `include_self_refs`, `in_scope`, `with_rename`, category filtering, library-file exclusion, `at_least_one`, and `all`.

## Control Flow

The normal flow starts with `Definition::usages`, computes a base `SearchScope` from the definition visibility and kind, intersects it with any caller-provided scope, derives the searched text name, and scans scope files with `memchr::memmem::Finder`. Each textual hit is checked for identifier boundaries, parsed lazily, descended into macro expansions when needed, and classified with `NameRefClass`, `NameClass`, or lifetime classification before a `FileReference` is emitted.

Special paths handle format-args template entries, `Self` type references, module `self`, `super`, and `crate` references, trait-associated items and impl counterparts, field shorthand, local/field read-write classification, and import/test exclusion. For short associated functions in inherent impls, `short_associated_function_fast_search` collects possible type aliases and use-renames for the containing ADT, searches for `Alias::function` or `Self::function`, and falls back to normal search if alias discovery grows too large.

## Dependencies

The module depends on `base_db` for source roots and crate enumeration, `hir` for definitions, visibility, crates, modules, types, source mapping, macro descent, and semantic classification, `syntax` AST/token APIs for walking and ranges, `memchr` for fast byte searches, `either`, `salsa`, `triomphe::Arc`, and `rustc_hash` collections. It also integrates with local `defs::{Definition, NameClass, NameRefClass}` and `traits::{as_trait_assoc_def, convert_to_def_in_trait}`.

## Integration Points

This is a core service for IDE features that need references: find usages, rename, highlighting, code lenses, and assists that depend on precise usage ranges. It bridges text search, macro-aware source mapping, HIR name resolution, and client-facing reference categories. The format-string branch ties into semantic support for `format_args!` templates and inline assembly operands.

## Risks

Scope selection is correctness-critical: overly narrow scopes miss references, while overly broad scopes can be slow. Identifier-boundary filtering is ASCII-biased and must stay aligned with Rust identifier behavior. Macro descent and original-range mapping can produce duplicates or miss synthetic references if expansion handling changes. The associated-function fast path intentionally permits false positives during alias discovery but must avoid false negatives. Read/write categorization is explicitly approximate for assignments. Category filtering can hide import/test usages if callers configure it incorrectly.

## Test and Build Signals

The file has no local `#[cfg(test)]` module in the listed source, so its strongest signals are integration tests in rust-analyzer reference, rename, and semantic features. Useful build signals are compiling `ide-db`, running rust-analyzer find-usages tests, and checking scenarios with local variables, fields, imports, test functions, lifetimes, trait associated items, macros, `format_args!`, and `Self`/module path references.
