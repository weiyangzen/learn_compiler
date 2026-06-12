# Research: sources/rustfmt/src/modules.rs

## Purpose
This file resolves Rust modules to the files and AST item collections rustfmt should format. It supports root crates, inline modules, external `mod foo;` files, `#[path]` attributes, and module declarations hidden inside supported macros.

## Important APIs/Data Structures
`Module<'a>` stores module span, items, inner attributes, and optional `ast::ModKind`. `ModResolver<'ast, 'psess>` owns the current directory, parse session, recursive flag, and `FileModMap`. `ModuleResolutionError` and `ModuleResolutionErrorKind` report parse, not-found, and duplicate-candidate failures. `SubModKind` models internal, external, and multi-external modules.

## Control Flow
`visit_crate` initializes the root directory from the crate filename, optionally recurses through items, then inserts the root file. `visit_mod_from_ast` and `visit_mod_outside_ast` scan items for `cfg_if`, `cfg_match`, and `mod` declarations. `visit_sub_mod` peeks the module kind, inserts external mappings, then temporarily updates directory state while recursively visiting loaded or parsed items.

## Dependencies
It relies on rustc AST and visitor traits, `Parser`/`ParseSess` module path and parsing APIs, `MetaVisitor`, skip detection, item helpers, and `modules::visitor` for macro-contained module extraction.

## Integration Points
`ModResolver::visit_crate` provides the file-to-module map consumed by formatting orchestration. It calls `Parser::parse_file_as_module` for external files and `ParseSess::default_submod_path` for rustc-compatible path resolution.

## Risks
Directory ownership and relative module paths are subtle, especially inline modules nested under `x.rs` plus `x/`. `cfg_attr(path = "...")` can produce multi-external candidates. Already-parsed files are skipped or reused to prevent cycles, but path canonicalization and Windows path rewriting are important.

## Test/Build Signals
No tests are embedded. Signals come from module-resolution integration tests, parser diagnostics, skip attributes, duplicate `a.rs`/`a/mod.rs` cases, and macro module declarations.
