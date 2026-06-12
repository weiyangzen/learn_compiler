# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_module_to_file.rs

## Purpose
Implements `move_module_to_file`, which extracts an inline Rust module body into a new module file and replaces the inline module with an external `mod name;` declaration.

## Important APIs/data structures
- `move_module_to_file(acc, ctx)` is the assist entry point.
- `ast::Module` and its `item_list` provide the inline module declaration and body.
- `IndentLevel` and `AstNodeEdit::dedent` normalize extracted contents.
- `AnchoredPathBuf` identifies the new file path relative to the current file.
- `SmolStr`, `itertools::Itertools`, and `stdx::format_to` are used to build nested module paths.
- HIR module APIs (`to_def`, `parent`, `is_mod_rs`, `has_path`) influence path placement.

## Control flow
1. Finds an inline `ast::Module` at the cursor and requires an item list.
2. Makes the assist available only before the module body opening curly, targeting the declaration header.
3. Finds the outermost containing module syntax and resolves it to get the parent module.
4. On edit, computes a destination path by considering parent module layout, nested inline module names, raw identifiers, and the special `r#mod` case.
5. Dedents and strips the inline module braces to produce the new file contents, adding a final newline when non-empty.
6. Replaces the inline module from the `mod` token through the end with `mod <name>;`.
7. Creates the destination file with the extracted contents.

## Dependencies
- Depends on HIR module resolution for correct relative paths.
- Depends on syntax indentation helpers to produce usable file contents.
- Uses assist builder file creation and text replacement operations in one source change.

## Integration points
- Registered as `AssistId::refactor_extract("move_module_to_file")`.
- Integrates with rust-analyzer's virtual file system through `builder.create_file`.
- Handles modules inside files loaded through `#[path]` attributes by anchoring paths to the current VFS file.

## Risks
- Path calculation is subtle for non-`mod.rs` parent modules, explicit path attributes, nested inline modules, and raw identifiers.
- The assist refuses when invoked inside the item list, which limits accidental body extraction but may surprise users who place the cursor in the body.
- Existing destination files or name collisions are not handled in this local logic.
- Extracted formatting assumes one indentation level should be removed from the module body.

## Test/build signals
- Tests cover extraction from root, nested modules, modules in `mod.rs`, modules with `#[path]`, empty bodies, raw identifiers, cursor gating before the curly, and replacement contents.
- Build signal is the ide-assists test suite with file-fixture support for multi-file source changes.
