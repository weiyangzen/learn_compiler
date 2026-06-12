# Research: sources/rust/compiler/rustc_expand/src/module.rs

## Purpose

This file resolves and parses out-of-line Rust modules. It maps `mod foo;` declarations and `#[path = "..."]` attributes to source files, tracks directory ownership for submodule lookup, detects circular inclusion, and reports module loading errors while returning dummy modules so expansion can continue.

## Important APIs and data structures

- `DirOwnership` tracks whether a directory path is owned by a file module and whether a relative directory component is pending.
- `ModulePathSuccess` returns a resolved file path plus updated ownership.
- `ParsedExternalMod` is the successful-or-dummy parse result consumed by expansion.
- `ModError` represents circular inclusion, block module restrictions, missing files, duplicate candidates, and parser errors.
- `parse_external_mod` resolves and parses a module file.
- `mod_dir_path` computes the directory path for child modules for inline or external modules.
- `mod_file_path_from_attr` handles `#[path = "..."]`.
- `default_submod_path` implements the `foo.rs` versus `foo/mod.rs` lookup convention.

## Control flow

`parse_external_mod` calls `mod_file_path`, rejects paths already present in `module.file_path_stack`, opens a parser with `new_parser_from_file`, parses the module body, appends inner attributes to the caller's attribute vector, and returns parsed items plus spans. If any `ModError` occurs, it reports the diagnostic and returns default items/spans with `had_parse_error` set.

`mod_file_path` first honors a valid `#[path]` attribute, treating that file as `mod.rs`-style ownership. Without `#[path]`, it delegates to `default_submod_path` and rejects file lookup from an unowned block module. `mod_dir_path` mirrors this resolution for modules whose children need a directory path without necessarily parsing a file.

## Dependencies

The file depends on `rustc_parse` for file parser creation and module parsing, `rustc_session::{Session, ParseSess}`, `rustc_ast` module item and attribute types, `rustc_attr_parsing::validate_attr::emit_malformed_attribute`, `rustc_feature::template`, `rustc_span` identifiers and fatal errors, `thin_vec`, and module diagnostics from `crate::errors`.

## Integration points

`crate::base::ModuleData` supplies the current file path stack and directory path. Expansion uses `ParsedExternalMod` to splice parsed module items into the AST and to propagate new `dir_path`/`dir_ownership` for nested modules. `default_submod_path` is public for rustfmt, so path resolution semantics here are shared outside rustc expansion.

## Risks

`#[path]` is read directly from raw attributes because expansion cannot wait for macros in attributes; malformed attributes raise a fatal error. Directory ownership rules are historically subtle, especially for `foo.rs` versus `foo/mod.rs`, inline modules, and `#[path]` files that contain sibling `mod` declarations. The code checks circular inclusion using exact `PathBuf` equality from the stack, so path normalization behavior matters. Missing-file and multiple-candidate diagnostics depend on source map `file_exists`.

## Test/build signals

Tests should cover `foo.rs`, `foo/mod.rs`, duplicate candidates, missing files, nested modules from `foo.rs`, inline module child lookup, `#[path]` on inline and external modules, malformed `#[path]`, block module restrictions, circular inclusion, parser errors in loaded files, and rustfmt-facing `default_submod_path` behavior.
