# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_struct_from_enum_variant.rs

## Purpose

This handler implements the `extract_struct_from_enum_variant` refactor assist. It converts an enum variant with named fields or a tuple variant with more than one field into a standalone struct, then rewrites the variant to wrap that new struct. It also updates constructor and pattern references where possible so `Enum::Variant { ... }` or `Enum::Variant(...)` become wrapped construction forms.

## Important APIs and Data Structures

- `extract_struct_from_enum_variant(acc, ctx)` is the public assist entry point used by the assist registry.
- `Either<ast::RecordFieldList, ast::TupleFieldList>` represents the eligible enum variant field list.
- `hir::EnumVariant`, `hir::Module`, `hir::ModuleDef`, and `Definition::EnumVariant(...).usages(...)` provide semantic identity and cross-file reference search.
- `SyntaxEditor`, `SyntaxFactory`, `Position`, and `AstNodeEdit` build and insert the new struct and rewrite the old variant.
- `PathTransform::generic_transformation` resolves field-list type paths from variant scope into enum scope and handles `Self`-like transformations in field types.
- `InsertUseConfig`, `ImportScope`, and `insert_use_with_editor` add imports when rewritten references in other modules need the new extracted struct path.

## Control Flow

The assist locates an `ast::Variant`, rejects ineligible unit/empty variants and single-field tuple variants, obtains the HIR enum variant, and checks the parent module's type namespace for an existing definition with the same name. It then registers a rewrite assist over the variant range.

Inside the edit closure, it searches all references to the enum variant and groups same-file references apart from other files. For each file, `process_references` maps semantic references back to AST path segments and determines whether an import is needed for a module not yet visited. `apply_references` wraps each constructor or pattern node with the extracted struct segment.

The handler then determines which enum generic parameters are used by the variant fields, transforms field type paths into the target scope, moves comments from the variant to the struct, creates the struct definition with inherited enum visibility where field visibility is absent, inserts it before the enum, and rewrites the variant's field list to a single tuple field of the new struct type.

## Dependencies

This file depends on rust-analyzer HIR and IDE database layers for semantic lookup, usage search, module visibility, import insertion, and path transformation. It depends on `syntax` AST types and `SyntaxEditor` for concrete syntax preserving edits. `either`, `itertools`, and `FxHashSet` support local representation and bookkeeping.

## Integration Points

The handler integrates with the assist registry through `AssistId::refactor_rewrite("extract_struct_from_enum_variant")`. It participates in multi-file edits by calling `builder.add_file_edits` for each referenced file and the defining file. It also uses the global assist config for import insertion and path-finding settings. Tests use the standard `crate::tests::{check_assist, check_assist_not_applicable}` harness.

## Risks

The largest risks are reference rewriting and generic handling. References inside macros are deliberately filtered because macro expansion ranges do not match source path-segment ranges. Cross-module edits rely on finding an insert-use scope and computing a usable module path. Generic extraction is token based, so unusual syntax around const generics, lifetimes, raw identifiers, or nested type constructs can be fragile. The assist also changes API shape by creating a new nominal struct and inheriting visibility, so visibility preservation matters for downstream code.

## Test and Build Signals

The inline test module covers record and tuple variants, comments, attributes, visibility, generic lifetimes/type/const params, `Self` replacement, existing-name rejection, empty/unit/single-field inapplicability, references in expressions and patterns, cross-module behavior, and macro non-rewrites. `cov_mark` checks cover the existing-definition rejection path. The relevant validation signal is the ide-assists test suite that runs these `check_assist` fixtures.
