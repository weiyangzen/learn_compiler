# Research: sources/rust/src/tools/rustfmt/src/modules.rs

## Purpose
This file resolves Rust modules to the files that rustfmt should format. It maps crate and submodule AST nodes to `FileName` keys, including normal `mod foo;`, inline modules, `#[path]` overrides, and module declarations found inside supported macros.

## Important APIs/data structures
`Module` wraps module span, items, inner attributes, and optional AST module kind. `ModResolver` owns the parse session, current directory, file-to-module map, and recursive flag. `ModuleResolutionError` and `ModuleResolutionErrorKind` describe parse, missing-file, and duplicate-candidate failures. `SubModKind` distinguishes external, multiple external, and internal modules.

## Control flow
`visit_crate` initializes the root directory, optionally walks submodules recursively, then inserts the root module. Walking scans AST items and supported macro calls, calls `visit_sub_mod`, peeks whether the module should be skipped or resolved, inserts file-map entries, updates the active directory, and recursively visits loaded or parsed items.

## Dependencies
The resolver delegates path calculation and parsing to `parse::parser::Parser` and `ParseSess`, reads attributes through `MetaVisitor` and `PathVisitor`, identifies declarations through `items::is_mod_decl`, and detects skip attributes through `contains_skip`.

## Integration points
Formatting setup uses the resulting `FileModMap` to know which source files and module bodies belong to a formatting run. The macro visitors in `modules/visitor.rs` extend discovery into `cfg_if!` and `cfg_match!`.

## Risks
Module path behavior must match rustc closely. Risks include duplicate `a.rs` and `a/mod.rs` handling, relative directory ownership for nested modules, ignored or skipped modules, already-parsed files, and custom paths hidden in `cfg_attr`.

## Test/build signals
Good signals include recursive formatting tests for nested modules, `#[path]`, inline modules, `cfg_if!` and `cfg_match!` module declarations, skipped modules, and duplicate candidate errors.
