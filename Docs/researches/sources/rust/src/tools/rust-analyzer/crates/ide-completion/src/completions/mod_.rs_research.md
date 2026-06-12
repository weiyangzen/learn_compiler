# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/mod_.rs

## Purpose

This file completes module declarations such as `mod $0;` by scanning the current source root for Rust files and directories that can be declared as child modules but are not already declared.

## Important APIs/Data Structures

The main API is `complete_mod(acc, ctx, mod_under_caret) -> Option<()>`. It returns `None` when the syntax is not a declaration-style module, such as `mod foo {}`.

Helper functions are `directory_to_look_for_submodules`, which computes the filesystem directory where child modules should be searched, and `module_chain_to_containing_module_file`, which accounts for inline module nesting.

Important external data structures are HIR `Module`, `VfsPath`, `SourceRoot`, and `FxHashSet` for existing child module names.

## Control Flow

`complete_mod` rejects module items with an item list. It determines the relevant parent module, compensating for the difference between `mod $0` and `mod f$0`. It locates the current module definition file, source root, and candidate child directory.

It collects existing child module declarations, then iterates every file in the source root. Candidate files must be `.rs`, must not be the current module definition file or declaration file, and must match Rust module layout rules: sibling `foo.rs`, child `foo/mod.rs`, or special `src/bin` behavior. Existing declarations are filtered out. The final label receives a semicolon if the typed module item lacks one.

## Dependencies

The file depends on HIR module APIs, `SourceDatabase` source-root access, VFS path operations, syntax AST modules, and crate-local completion item construction.

## Integration Points

This producer integrates with name-context completion for `NameKind::Module`. It relies on the database source root rather than direct filesystem access, so it respects rust-analyzer's virtual file system and test fixtures.

## Risks

Module path rules are nuanced. Inline modules, `mod.rs`, crate roots, `main.rs`, `lib.rs`, `src/bin`, and partial names all affect the directory search. Incorrect parent-module selection can suggest modules in the wrong directory. Source-root iteration can also be expensive in large workspaces, though filtering is simple.

## Test/Build Signals

Tests cover `lib.rs`, `main.rs`, nested test modules, partial names, existing declarations, module bodies that must not complete, ignored deeper files, and semicolon insertion. Focused validation should run module completion tests in `ide-completion`.
