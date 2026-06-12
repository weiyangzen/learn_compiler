# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_constant.rs

## Purpose

This handler implements the `generate_constant` quick fix. When an unresolved uppercase path-like name appears in an expression, it generates a `const` definition with the inferred expression type either near the use site or inside the target module path.

## Important APIs and Data Structures

- `generate_constant(acc, ctx)` is the assist entry point.
- `ast::NameRef`, `ast::Path`, `ast::Expr`, and `ast::Stmt` locate the unresolved constant use and insertion context.
- `NameRefClass::classify` determines whether path segments are already defined.
- `hir::Module`, `HasVisibility`, and `target_data_for_generate_constant` decide where to insert constants for existing visible modules.
- `get_text_for_generate_constant` builds nested `mod` and `const` text for unresolved path prefixes.

## Control Flow

The handler finds a name reference at the cursor, rejects names containing characters other than uppercase letters and underscores, and rejects already-resolved references. It finds the containing expression and statement, infers the expression type, and displays the type in the current module.

It then walks the full path segments. Existing visible module segments move the insertion target into that module. Any unresolved trailing path segments are collected so the generated text can create nested modules and finally the constant. The assist rejects paths where the selected path has a parent path, since it is not the final segment. The edit inserts plain text at the computed offset, switching files when insertion belongs to another module file.

## Dependencies

The handler depends on HIR type inference and display, definition classification, module visibility, source mapping for module definitions, `IndentLevel`, and raw text insertion. It uses syntax only for locating insertion offsets and formatting indentation.

## Integration Points

The assist is registered as `AssistId::quick_fix("generate_constant")`. It can edit another file via `builder.edit_file(file_id)` before insertion. It uses `$0` in generated text as the placeholder for the constant value.

## Risks

The generated code is text-based rather than AST-based, so formatting and edge cases around inline modules are hand-managed. The uppercase-name heuristic is simple and may reject valid constants with digits or raw identifiers. Generating nested modules for unresolved path prefixes can create public modules and constants that may not match the user's intended structure. Cross-file insertion depends on module source mapping.

## Test and Build Signals

Tests cover trivial local constant generation, already-defined rejection, lowercase rejection, constants in existing modules, longer module paths, creating unresolved nested modules, and rejecting non-final path segments. `cov_mark` checks cover already-defined, non-constant-name, and non-final-segment paths.
