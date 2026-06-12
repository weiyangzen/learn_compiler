# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower/path.rs

## Purpose

This file lowers syntax paths into `expr_store::path::Path` values while preserving enough structure for generics, qualified paths, `$crate`, type anchors, `Self`, `super`, use-tree qualifiers, and local-inner-macro behavior. It also provides a low-memory helper for mapping HIR path segment indexes back to AST path segments.

## Important APIs/Data Structures

- `lower_path(collector, path, impl_trait_lower_fn) -> Option<Path>` is the lowering entry point.
- `hir_segment_to_ast_segment(path, segment_idx) -> Option<ast::PathSegment>` maps a lowered HIR segment index back to syntax.
- Test-only `SEGMENT_LOWERING_MAP` records AST segment to HIR index mapping for validating `hir_segment_to_ast_segment`.
- Lowered output uses `Path::BarePath` for simple paths and `Path::Normal` with `NormalPath` for paths with generic args or a type anchor.
- `GenericArgs`, `GenericArg`, and `AssociatedTypeBinding` are built by delegating generic argument lowering to `ExprCollector`.

## Control Flow

`lower_path` walks the syntax path bottom-up. For each segment it classifies the path kind and pushes segment names/generic args into reversed vectors, then reverses them before constructing the final `ModPath`.

Name segments lower ordinary identifiers, special-case `$crate` by resolving the macro call crate root from hygiene, and collect generic arguments from angle brackets, `Fn(...) -> ...` parenthesized path syntax, or return-type notation. `Self` type segments lower to the `Self` name. `crate`, `self`, and `super` segments update `PathKind` and reject invalid keyword placement in the middle of a qualified path.

Qualified type paths are handled specially. `<T>::foo` stores `T` as a `type_anchor`. `<T as Trait<A>>::Foo` lowers the trait path, copies its module path and generic args into the current path, then injects `T` as the first self-type generic argument for the trait segment.

When no direct qualifier exists, the local `qualifier` helper can climb through a containing use-tree list so paths inside grouped imports are lowered relative to their parent use tree. After segment reversal, the function handles `local_inner_macros` by rewriting a single-segment macro path to a crate-root kind when the expansion context requires it. A final guard removes invalid trailing self-type generic args for malformed `<T as Trait>` without an associated item.

`hir_segment_to_ast_segment` intentionally recomputes a filtered segment iterator instead of storing all segment source maps. It skips path-kind keywords, type-anchor syntax, `$crate`, and malformed segments, and splices trait-ref segments for qualified paths.

## Dependencies

The module depends on `syntax::ast` path segment APIs, `hir_expand::mod_path::{ModPath, PathKind, resolve_crate_root}`, hygiene through the collector's expander, interned module paths, names, and `ExprCollector` type/generic lowering helpers.

It depends on `expr_store::path` for the target `Path` and generic-argument structures, and on `type_ref::TypeRef` for allocating lowered trait paths as type refs during qualified-path handling.

## Integration Points

`ExprCollector::lower_path` in `lower.rs` delegates directly here. Paths lowered by this file are used in expression paths, pattern paths, type refs, trait refs, record literals, method/generic args, inline asm `sym` operands, and desugarings that need ordinary paths.

The source-mapping helper is re-exported by `lower.rs` for IDE features that need to recover syntax segments from HIR path segments without a dedicated per-segment source map. The test module validates that this helper remains synchronized with the lowering algorithm.

## Risks

The function is tightly coupled to `hir_segment_to_ast_segment`; any change in segment filtering, reversal, qualified-path expansion, or self-type injection can break IDE source mapping without changing the `Path` data structure.

Bottom-up traversal through use-tree ancestors is marked imprecise. Changes around grouped imports can affect path resolution in use trees. `$crate` and `local_inner_macros` depend on expansion hygiene and macro call context, making macro-generated paths a high-risk area.

Qualified paths are especially sensitive because `<T as Trait>` is represented by injecting a self-type generic argument into the trait path. The trailing malformed-path guard exists to prevent downstream panics; removing or misplacing it can destabilize hir-ty lowering on incomplete code.

## Test/Build Signals

The adjacent tests cover HIR-to-AST segment mapping for plain paths, qualified trait refs, crate/self/super paths, type anchors, super in the middle, invalid keyword positions, and `Fn::(A, B) -> C` parenthesized syntax. Additional useful tests would cover `$crate`, local-inner-macro paths, grouped use-tree lowering, associated type bindings, return-type notation, and generic args on qualified trait paths.
