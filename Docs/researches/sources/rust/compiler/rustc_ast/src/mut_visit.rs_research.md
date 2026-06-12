# Research: sources/rust/compiler/rustc_ast/src/mut_visit.rs

## Purpose

`mut_visit.rs` defines the mutable AST visitor infrastructure. A `MutVisitor` mutates AST nodes in place and can also filter or expand lists of nodes, which is central to macro expansion and other AST transformations.

## Important APIs and Data Structures

- Internal `MutVisitable<V>` trait drives node-specific mutable visiting with an optional `Extra` context.
- Public `MutWalkable<V>` trait provides default recursive walking.
- The `sealed::MutVisitorResult` compatibility layer maps visitor results to `()`.
- Macros define most boilerplate: `visit_visitable`, `visit_visitable_with`, `walk_walkable`, `impl_visitable`, `impl_walkable`, `impl_visitable_noop`, `impl_visitable_list`, `impl_visitable_direct`, `impl_visitable_calling_walkable`, `define_named_walk`, `generate_flat_map_visitor_fns`, and `generate_walk_flat_map_fns`.
- `super::common_visitor_and_walkers!((mut) MutVisitor)` generates the actual `MutVisitor` trait and default walkers from shared visitor definitions.
- Flat-map helpers include generated list functions plus `walk_flat_map_pat_field`, `walk_filter_map_expr`, `walk_flat_map_stmt`, and `walk_flat_map_stmt_kind`.

## Control Flow

Container implementations recursively visit boxes, options, spans, slices, vectors, and tuples. Generated visitor methods usually call a visitor hook, then default to walking children. ThinVec flat-map visitors replace lists in place through `FlatMapInPlace`, enabling item, statement, parameter, arm, field, variant, and predicate transformations. `walk_flat_map_stmt` visits a statement ID, transforms its kind, rebuilds statements, visits the span only for single-output statements, and panics if a default transform would clone one `NodeId` into multiple statements.

## Dependencies

The file depends on `rustc_data_structures::flat_map_in_place`, `rustc_span` identity/span types, `SmallVec`, `ThinVec`, AST definitions from `crate::ast`, tokenstream types, and shared visitor context/types from `crate::visit`.

## Integration Points

Macro expansion is called out as a primary `MutVisitor` user. Other AST rewrites can implement `MutVisitor` to mutate IDs, spans, attributes, tokens, items, expressions, patterns, and type structures. The shared `common_visitor_and_walkers!` macro keeps mutable and immutable visitor coverage aligned.

## Risks

Running arbitrary mutable visitors before macro expansion can miss syntax produced later by macros. Flat-mapping can duplicate or drop nodes, so `NodeId` handling is fragile; the default statement walker refuses multi-output statement transforms to avoid ID cloning. Because much of the visitor surface is macro-generated, adding AST variants requires updating shared visitor definitions or traversal coverage can silently become incomplete.

## Test and Build Signals

Compilation verifies macro-generated visitor signatures against AST definitions. Macro expansion tests, AST transformation tests, and visitor traversal coverage tests are important. Any changes around statement flat-mapping should exercise ID uniqueness and multi-statement expansion behavior.
