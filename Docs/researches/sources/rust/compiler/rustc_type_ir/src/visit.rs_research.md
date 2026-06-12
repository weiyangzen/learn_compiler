# Research: sources/rust/compiler/rustc_type_ir/src/visit.rs

## Purpose

`visit.rs` implements the read-only traversal framework for `rustc_type_ir` values. It defines how complex type-containing structures expose their children, how visitors customize behavior at important type-system nodes, and convenience predicates based on precomputed type flags and binder-depth metadata.

## Important APIs and Data Structures

- `TypeVisitable<I>` is implemented for any traversable value and provides `visit_with`.
- `TypeSuperVisitable<I>` is implemented for recursive type-system nodes and provides default recursive traversal from within visitor methods.
- `TypeVisitor<I>` defines overridable hooks for binders, types, regions, consts, predicates, clauses, and error guarantees.
- Container impls cover tuples, `Option`, `Result`, `Arc`, `Box`, `Vec`, `ThinVec`, `SmallVec`, slices, `IndexVec`, and `IndexSet`.
- `Flags` abstracts `flags()` and `outer_exclusive_binder()` for flag-based traversal shortcuts.
- `TypeVisitableExt<I>` adds predicates such as `has_aliases`, `has_opaque_types`, `has_coroutines`, `references_error`, `has_infer`, `has_param`, `has_bound_vars`, and binder escape checks.
- Internal visitors `HasTypeFlagsVisitor`, `HasEscapingVarsVisitor`, and `HasErrorVisitor` implement the extension predicates.

## Control Flow

A traversal starts by calling `value.visit_with(visitor)`. Ordinary container impls visit elements in order and short-circuit using `VisitorResult`/`ControlFlow`. Important type nodes transfer control to `TypeVisitor` methods; defaults recurse through `super_visit_with` except for non-recursive regions. `HasTypeFlagsVisitor` intentionally stops at `Ty`, `Const`, `Predicate`, and `Clauses` nodes and checks their cached flags rather than walking inside them, with a special binder check for bound vars declared by the binder itself. `HasEscapingVarsVisitor` shifts the tracked De Bruijn index on binder entry/exit and compares `outer_exclusive_binder()` against that threshold. Error lookup first checks flags, then searches for the actual guarantee.

## Dependencies

The file depends on `rustc_ast_ir::visit::VisitorResult`, `try_visit`, `walk_visitable_list`, `rustc_index::IndexVec`, `smallvec`, `thin_vec`, `indexmap`, `Arc`, `ControlFlow`, `Interner`, `TypeFlags`, and crate type definitions for binders, regions, consts, predicates, and clauses.

## Integration Points

Derive macros in `rustc_type_ir_macros` generate `TypeVisitable` implementations that use this framework. Type-checking, trait solving, normalization, diagnostics, and borrow checking use the extension predicates to cheaply ask whether a type contains inference variables, placeholders, aliases, bound vars, errors, or regions. Closure/coroutine code uses these traits for self-borrow detection and bound-region folding.

## Risks

Visitor implementors must call `super_visit_with` when they want default recursion; omitting it intentionally prunes traversal. Cached flags must stay accurate or extension predicates can return false results or panic when an expected error guarantee is missing. Binder-depth shifting must be balanced or escaping-variable detection becomes unsound. Container traversal order and short-circuit semantics may affect diagnostics or performance.

## Test and Build Signals

Signals include successful macro-derived visitor impls, type-system tests for inference/placeholder/region detection, diagnostics that depend on `ErrorGuaranteed`, and higher-ranked type tests involving escaping bound vars. Performance regressions would likely show in compiler benchmarks because flag visitors are hot shortcuts.
