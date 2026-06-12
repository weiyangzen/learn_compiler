# Research: sources/rust/src/tools/rust-analyzer/crates/ide-db/src/documentation.rs

## Purpose

This file provides documentation-attribute utilities for IDE features. It wraps borrowed or owned doc strings in a common `Documentation` type and defines the `HasDocs` trait used to retrieve HIR documentation, documentation rangemaps, and resolved doc links from many HIR definition handles.

## Important APIs and Data Structures

- `Documentation<'db>(Cow<'db, str>)`: compact wrapper around borrowed or owned documentation text.
- `Documentation::new_owned`, `new_borrowed`, `into_owned`, and `as_str`: constructors and accessors for ownership management at IDE API boundaries.
- `HasDocs`: extension trait requiring `hir::HasAttrs + Copy`. It provides:
  - `docs`: returns an optional `Documentation` by converting `hir::Docs` into borrowed or owned plain docs text.
  - `docs_with_rangemap`: returns optional `Cow<'_, hir::Docs>` so callers can preserve source range mapping when available.
  - `resolve_doc_path`: resolves an intra-doc link against the implementing HIR item.
- `impl_has_docs!`: macro implementing default `HasDocs` behavior for many HIR definitions, including enum variants, fields, statics, consts, traits, type aliases, macros, functions, ADTs, modules, impls, crates, assoc items, structs, unions, and enums.
- Custom `HasDocs for hir::ExternCrateDecl`: combines declaration docs and resolved crate docs when both exist.

## Control Flow

The default `HasDocs::docs` calls `docs_with_rangemap`, converts borrowed HIR docs to borrowed `Documentation`, converts owned HIR docs to owned plain docs, and returns `None` when no documentation exists. The default `docs_with_rangemap` simply wraps `self.hir_docs(db)` in `Cow::Borrowed`. `resolve_doc_path` delegates to `hir::resolve_doc_path_on`.

Extern crate declarations override both docs paths. They first resolve the referenced crate and retrieve docs from both the declaration and the crate. If neither exists, they return `None`; if one exists, they return it borrowed; if both exist, they concatenate declaration docs, a blank line, and crate docs. The rangemap-preserving version performs the same merge at the `hir::Docs` level by cloning and appending.

## Dependencies

- Uses `std::borrow::Cow` to avoid copying docs unless merging or ownership conversion is needed.
- Depends on `hir::{HasAttrs, db::HirDatabase, resolve_doc_path_on}` and concrete HIR definition types.
- Uses `hir::Docs` indirectly for rangemap-preserving documentation.
- Relies on `resolved_crate`, `hir_docs`, `docs`, `into_docs`, `append_str`, and `append` methods supplied by HIR docs APIs.

## Integration Points

This trait is imported by `defs.rs` and likely other IDE features that need hover text, documentation popups, completion docs, or doc-link navigation. The rangemap form is important for markdown link resolution and source mapping. Extern crate behavior integrates declaration-level docs with crate-root docs so `extern crate` hover can expose both local declaration comments and upstream crate documentation.

## Risks

- Merging extern crate docs allocates and clones only when both declaration and crate docs exist; callers must be prepared for either borrowed or owned docs.
- `docs` discards rangemap information by returning plain text, so features needing link ranges should call `docs_with_rangemap`.
- `ExternCrateDecl` docs depend on `resolved_crate`; unresolved declarations return no crate docs even if declaration docs might exist. In this implementation, `self.resolved_crate(db)?` is evaluated before `decl_docs`, so an unresolved crate means `None` for the whole override.
- The macro list must be kept current when new HIR definition handle types need default documentation behavior.

## Test and Build Signals

No tests live in this file. Build signals come from compiling HIR and IDE crates that rely on the trait implementations. Behavioral test coverage should include hover/completion docs for ordinary items, doc-link resolution, borrowed versus owned docs handling, extern crate declarations with only declaration docs, only crate docs, both docs, and unresolved crates.
