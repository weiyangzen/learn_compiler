# Research: sources/rust-bindgen/bindgen/ir/template.rs

## Purpose
`template.rs` defines IR support for C++ template declarations and concrete template instantiations. It provides traits for discovering template parameters, deciding whether an item is a named template parameter, modeling instantiations, checking opacity, and tracing template dependency edges.

## Important APIs/data structures
- `TemplateParameters` exposes `self_template_params`, `num_self_template_params`, `all_template_params`, and `used_template_params`.
- `AsTemplateParam` identifies named template type parameter items.
- `TemplateInstantiation` stores the template definition `TypeId` and concrete argument `TypeId`s.
- `TemplateInstantiation::from_ty` tries to parse an instantiation directly from Clang type/cursor data.

## Control flow
- `all_template_params` walks item ancestors from outermost to innermost and concatenates each declaration's own parameters.
- `used_template_params` is codegen-phase only and filters all parameters through `BindgenContext::uses_template_parameter`.
- `from_ty` collects template argument types from direct and canonical Clang template args, resolves each argument as an item, finds the template definition via type alias declarations, specialized cursors, or nested `TemplateRef`s, and returns a `TemplateInstantiation`.
- `IsOpaque for TemplateInstantiation` first checks whether the template definition is opaque, then builds a name including argument paths and checks `opaque_by_name`.
- `Trace` emits a `TemplateDeclaration` edge to the definition and `TemplateArgument` edges to each argument.

## Dependencies
This file depends on `BindgenContext`, `ItemId`, `TypeId`, `Item`, `ItemAncestors`, `IsOpaque`, traversal edge traits, and Clang wrappers/sys constants.

## Integration points
- `context.rs` has additional template-instantiation reconstruction for libclang AST shapes that cannot be handled solely by `from_ty`.
- `item.rs` and `ty.rs` implement `TemplateParameters`/`AsTemplateParam` for items and types.
- Analysis modules consume template traces and context-computed used-template-parameter maps.
- Codegen uses `template_definition`, `template_arguments`, and used parameter lists to generate generic bindings and monomorphized names.

## Risks
- C++ template specialization is explicitly unsupported by the module-level documentation.
- Clang does not always expose template arguments consistently; this file has fallbacks but not full coverage.
- Opacity matching for nested template arguments is known incomplete because canonical names omit nested argument spellings.
- `used_template_params` panics if called before codegen phase.
- Non-type and template-template parameters cannot become Rust generic parameters and often force opacity or skipped instantiation elsewhere.

## Test/build signals
- There are no local tests.
- Practical validation comes from generated bindings for class templates, alias templates, nested templates, template parameter usage minimization, opaque template regexes, and traversal-based analyses.
