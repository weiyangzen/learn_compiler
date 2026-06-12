# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_bool_to_enum.rs

## Purpose
This handler converts a boolean local, parameter, field, const, or static into a generated `Bool` enum with `True` and `False` variants, then rewrites initializers, assignments, reads, patterns, and cross-module references to use the enum.

## Important APIs/Data Structures
- `convert_bool_to_enum(acc, ctx)` coordinates discovery, enum insertion, initializer rewrite, usage search, usage replacement, and delayed imports.
- `BoolNodeData` carries the selected syntax node, name, type annotation, initializer, and semantic `Definition`.
- `find_bool_node` identifies supported bool definitions and rejects non-bool types.
- `replace_usages` handles reads, writes, negations, record expressions/patterns, associated consts, and method-call receiver contexts.
- `FileReferenceWithImport` and `augment_references_with_imports` attach import edits for references outside the enum's target module.
- `add_enum_def`, `node_to_insert_before`, and `make_bool_enum` generate and place `#[derive(PartialEq, Eq)] enum Bool { True, False }`.

## Control Flow
The assist resolves the selected name to a supported bool definition and its nearest non-block module. The edit replaces a type annotation with `Bool`, rewrites any initializer through `bool_expr_to_enum_expr`, searches all usages of the target definition, inserts the enum definition before the nearest enclosing item/module boundary, and then iterates references in reverse range order to keep edits stable. Usage rewriting handles direct expressions as `name == Bool::True`, negations as `expr == Bool::False`, assignments as enum-valued right-hand sides, record field shorthand and patterns by recursively rewriting introduced locals, associated const annotations, method receivers with parenthesized comparisons, and cross-module imports after usage edits.

## Dependencies
The file depends on `ide_db` usage search, definition abstraction, import insertion, source change building, file IDs, and `FxHashSet`; `hir` module definitions and module path resolution; `syntax` AST factories and edit helpers; `itertools`; and local record-field replacement utilities.

## Integration Points
The assist integrates with semantic usage search across files and can add edits in multiple files through `SourceChangeBuilder::edit_file`. It also integrates with import configuration for inserting paths to the generated enum in modules that reference the converted item.

## Risks
This is a broad refactoring with high semantic risk. It assumes the enum name `Bool` is available in the insertion scope and aborts enum insertion if not, but the top-level handler ignores the `Option` return from `add_enum_def`, so collision behavior should be watched carefully. Cross-file import insertion, record shorthand recursion, literal patterns, assignment detection, and method receiver rewrites can interact in subtle ways. It also hardcodes `Bool::True`/`Bool::False`, so any missed import or scope issue can leave invalid code.

## Test/Build Signals
The test module is very large and exercises locals, parameters, fields, consts, statics, assignments, negations, record expressions, record patterns, shorthand, literal patterns, cross-module imports, method receivers, non-bool rejection, and enum-name conflicts. Numerous coverage markers document important edge paths such as replacement of annotations, assignments, negations, records, and non-applicability for non-bool definitions.
