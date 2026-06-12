# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/moniker.rs

## Purpose

`moniker.rs` generates LSIF/LSP monikers for Rust definitions. A moniker identifies a symbol across files and crates, distinguishes imports from exports, and supplies package information for indexing and cross-repository navigation.

## Important APIs/data structures

- `moniker(db, FilePosition) -> Option<RangeInfo<Vec<MonikerResult>>>` is the IDE entry point.
- `MonikerResult` is either `Moniker(Moniker)` for externally identifiable definitions or `Local { enclosing_moniker }` for locals, labels, and generic parameters.
- `Moniker` contains a `MonikerIdentifier`, `MonikerKind`, and `PackageInformation`.
- `MonikerIdentifier { crate_name, description }` formats as `crate::path::symbol`.
- `MonikerDescriptor` pairs a path component name with a `MonikerDescriptorKind`.
- `SymbolInformationKind` classifies Rust definitions into LSIF/SCIP-like categories.
- `def_to_kind`, `def_to_moniker`, and `MonikerResult::from_def` expose conversion from `ide_db::defs::Definition`.

## Control flow

`moniker` parses the file, finds the current crate via `crates_for`, selects a best token at the cursor, and special-cases doc comments by resolving documentation links through `token_as_doc_comment`. For normal tokens, it descends into macro expansions, classifies tokens with `IdentClass`, converts definitions to monikers, deduplicates them, and returns the original token range with the result vector.

`def_to_moniker` routes local-like definitions to `Local` and all other definitions to `def_to_non_local_moniker`. The non-local builder finds the containing module and crate, walks enclosing definitions outward, creates reversed descriptor components, handles `impl` self/trait type descriptors specially, reverses the path, and attaches crate origin metadata. The moniker kind is `Export` when the referenced crate equals the current crate and `Import` otherwise.

## Dependencies

- `hir` supplies definitions, crates, assoc-item metadata, macro kinds, display rendering, and crate origins.
- `ide_db` supplies `RootDatabase`, `FilePosition`, `Definition`, token classification, and crate metadata.
- `syntax` supplies token kinds and AST node support.
- `itertools::Itertools` is used for joining and deduplication.
- `parent_module::crates_for` determines the current crate for a file.
- `doc_links::token_as_doc_comment` allows monikers from documentation links.

## Integration points

This file sits between semantic definition resolution and LSIF/LSP-facing moniker responses. It integrates with documentation-link navigation, macro-aware token descent, crate origin metadata, and HIR display formatting. Package metadata is derived from `CrateOrigin`, including local crates, library crates, rustc crates, and language crates.

## Risks

- Definitions without modules or names often return `None`; unsupported builtins and tuple fields do not get monikers.
- `impl` moniker descriptors depend on display rendering of self and trait types; failures fall back to generic display and log an error.
- Current crate detection uses `crates_for(...).pop()?`, so multi-crate files depend on sorted crate selection.
- Package `version` is overloaded for rustc/lang origins with source URLs, which may be surprising to clients expecting semantic versions.
- Visibility is intentionally ignored, so private items can still receive monikers.

## Test/build signals

The in-file tests cover imported and exported functions, trait members, associated constants/types, trait impl functions, fields, and local variables with enclosing monikers. Build signals include successful compilation of `def_to_kind` match coverage against the current `Definition` enum and the `moniker` analysis tests in the `ide` crate.
