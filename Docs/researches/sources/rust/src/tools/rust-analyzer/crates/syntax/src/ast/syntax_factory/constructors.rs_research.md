# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/syntax_factory/constructors.rs

## Purpose
This file implements `SyntaxFactory` methods as wrappers over `ast::make` constructors. Each method returns update-ready AST nodes and, when the factory has mappings enabled, records how input AST nodes correspond to output AST nodes.

It is the bridge between simple AST construction and syntax-editor-aware construction.

## Important APIs/Data Structures
- `impl SyntaxFactory` contains mapped wrappers for names, lifetimes, types, paths, use trees, parameters, generics, fields, variants, items, expressions, patterns, statements, attributes, token trees, and extension constructors.
- Uses `SyntaxMappingBuilder` to map cloned input syntax nodes to output syntax nodes.
- Uses `clone_for_update()` so returned nodes can be edited.
- Uses generated traits such as `HasName`, `HasVisibility`, `HasGenericParams`, `HasGenericArgs`, `HasAttrs`, `HasLoopBody`, `HasArgList`, `HasTypeBounds`, and `RangeItem` to find corresponding output children.
- `iterator_input` collects iterator inputs and their original syntax nodes before constructing output.

## Control Flow
Most wrappers follow this pattern:
1. Clone or collect input AST nodes.
2. Call the corresponding `make::*` constructor.
3. Call `clone_for_update()` on the result.
4. If mappings are enabled, create a `SyntaxMappingBuilder` rooted at the output node.
5. Map each input node to the corresponding output child using generated accessors or ordered child iteration.
6. Finish the builder into the factory's accumulated mapping.

The tail `ext` constructor block provides convenience wrappers such as `ident_path`, `path_from_idents`, `token_tree_from_node`, `expr_unit`, `ty_option`, and `ty_result`.

`iterator_input` is a safety mechanism: it eagerly collects inputs so mapping construction does not evaluate iterators while a mapping `RefCell` borrow is active.

## Dependencies
- Depends on `either::Either`.
- Imports crate AST types, `AstNode`, `Edition`, syntax node/token/element types, `SyntaxKind`, `make`, and many generated AST traits.
- Depends on `SyntaxFactory` from the parent module and `SyntaxMappingBuilder` from `syntax_editor`.

## Integration Points
- Used by syntax-editing/refactoring code that needs generated syntax plus source mappings.
- Wraps nearly every relevant `make.rs` constructor, so it mirrors that module's AST surface.
- Mapping results are intended to be consumed by `SyntaxEditor`.
- Extension helpers duplicate some `make::ext` behavior while preserving factory conventions.

## Risks
- Mapping code commonly uses `unwrap` on expected output children; grammar or constructor shape changes can panic.
- Ordered `map_children` calls assume constructor output preserves input ordering exactly.
- If a wrapper forgets to map an input, downstream syntax editing features may lose range/cursor associations.
- Holding `RefCell` borrows across nested factory calls can panic; `iterator_input` addresses one known class of this issue.
- Because it delegates construction to `make.rs`, it inherits string-parse constructor risks from that layer.

## Test/Build Signals
- Build failures identify drift between generated AST accessors and mapping code.
- Syntax-editor tests should verify mappings for constructed types, paths, generics, fields, expressions, and patterns.
- Runtime panics during factory construction usually indicate an output shape mismatch.
- Regression tests for nested iterator inputs are important for preventing `RefCell` borrow panics.
