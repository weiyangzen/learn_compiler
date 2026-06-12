# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/expr_store/lower.rs

## Purpose

This file is the main AST-to-HIR lowering implementation for `hir-def` expression stores. It converts parsed `syntax::ast` nodes into arena-backed `hir` expressions, patterns, type refs, lifetimes, paths, labels, generic metadata, and source maps used by rust-analyzer semantic analysis. Public entry points lower bodies, standalone type refs, generic params, impls, traits, type aliases, and function signatures.

It also owns most desugaring for language constructs that are not represented directly in HIR: async/gen functions and blocks become coroutine closures, `while`, `for`, `try` blocks, and `?` become lower-level control-flow expressions, macro calls are expanded before recursive lowering, and source-map entries are maintained for IDE lookups.

## Important APIs/Data Structures

- `lower_body(...) -> (Body, BodySourceMap)` builds a full body from optional parameter and body AST, including `self` parameter handling, cfg filtering, `#[rust_analyzer::skip]`, async/gen body transformation, expression roots, and source mapping.
- `lower_type_ref`, `lower_generic_params`, `lower_impl`, `lower_trait`, `lower_type_alias`, and `lower_function` are query-facing helpers that create an `ExprCollector`, lower the requested syntax surface, finish the `ExpressionStoreBuilder`, and return typed results.
- `ExprCollector<'db>` is the central mutable lowering context. It holds the database, cfg options, macro `Expander`, current `DefMap`/module, lazy lang items, the `ExpressionStoreBuilder`, label ribs, binding ownership state, try-block state, coroutine state, hygiene state, and generated-name counter.
- `BindingList` tracks bindings in a pattern, detects repeated bindings, inconsistent modes, and or-pattern variables that are not bound across all alternatives.
- `RibKind`, `LabelRib`, and label helpers model label visibility across closures, const blocks, and macro definitions.
- Allocation helpers such as `alloc_expr`, `alloc_pat`, `alloc_type_ref`, `alloc_lifetime_ref`, `alloc_label_desugared`, and desugared variants are responsible for arena allocation and syntax-to-HIR maps.
- Re-exported helpers `hir_segment_to_ast_segment`, `hir_assoc_type_binding_to_ast`, and `hir_generic_arg_to_ast` support IDE mapping from HIR paths/generic arguments back to syntax.

## Control Flow

The top-level lowering flow constructs an `ExprCollector`, lowers parameters first, then lowers a body under `with_expr_root`. For ordinary functions this is a direct recursive expression lowering; for async/gen functions, `collect` wraps the lowered body with `lower_coroutine_body_with_moved_arguments` so parameters are moved into the generated coroutine body with explicit `let` statements.

Expression lowering is centralized in `maybe_collect_expr`. It checks cfg first, then matches every `ast::Expr` variant. Simple constructs allocate direct HIR nodes. Structured constructs recurse into subexpressions, patterns, or blocks. Desugared constructs synthesize HIR:

- `while` becomes `loop { if condition { body } else { break } }`.
- `for` becomes `IntoIterator::into_iter`, `Iterator::next`, and `Option::{Some,None}` match/loop structure.
- `try {}` becomes a labeled block calling `Try::from_output`, with optional typed wrapper for heterogeneous try blocks.
- `?` becomes a `Try::branch` match that either yields the continue value or returns/breaks a converted residual.
- async/gen blocks and closures become coroutine closures with appropriate `CoroutineKind`, `CoroutineSource`, and capture mode.

Block lowering temporarily switches to a block-local `DefMap` when a block has its own item scope, collects statements, detects tail expressions including macro-expanded statement tails, then restores prior module and macro-definition counters.

Pattern lowering recurses through all pattern variants and can also reinterpret expressions as destructuring-assignment patterns. Identifier patterns consult name resolution to distinguish local bindings from constants or unit/tuple constructors. Or-pattern lowering reuses a `BindingList` across alternatives to mark binding consistency issues.

Macro lowering uses `collect_macro_call`, which first checks block-scope macro invocations, otherwise resolves through the current `DefMap`, enters expansions through `Expander`, records expansions, emits unresolved macro diagnostics when requested, and then invokes a caller-provided lowering callback for the expanded AST type.

## Dependencies

This file depends heavily on `syntax::ast` for parsed Rust syntax, `hir_expand` for file IDs, macro expansion, hygiene, names, and module paths, `base_db`/`cfg` for crate cfg options, and `rustc_abi` for ABI parsing. It builds `crate::hir` structures (`Expr`, `Pat`, `Statement`, `Binding`, `Label`, `GenericParams`), `crate::type_ref` structures (`TypeRef`, `TypeBound`, `ConstRef`, `PathId`), `crate::expr_store` builders and source maps, and name resolution facilities from `nameres`.

Submodules provide focused lowering for path syntax, generic parameter collection, inline assembly, and `format_args!`. `ExprCollector` calls into those modules for `lower_path`, generic collection, `lower_inline_asm`, and `collect_format_args`.

## Integration Points

The file is a query implementation layer between parsed syntax and later HIR/type inference. The produced `Body`, `ExpressionStore`, `GenericParams`, `TypeRefId`, `TraitRef`, `PathId`, and source maps are consumed by name resolution, type inference, diagnostics, assists, navigation, and IDE features. Source-map writes are as important as HIR allocation: expression/pattern/type/lifetime/label maps let semantic queries move between user syntax and lowered representation, including macro-expanded files.

Lang-item paths are emitted for desugarings that need core traits or constructors, including `Future`, `Iterator`, `Try`, `ControlFlow`, `Option`, and formatting APIs. The file also integrates cfg diagnostics, unresolved macro diagnostics, extern function pattern diagnostics, await-outside-async diagnostics, and label reachability diagnostics into `ExpressionStoreDiagnostics`.

## Risks

Lowering changes have a large blast radius because many semantic features assume exact HIR shapes and source maps. Desugaring must preserve rustc semantics closely enough for inference and diagnostics; known risk areas include async/gen parameter capture/drop order, try-block residual conversion, `while` condition temporary drop semantics, and format/asm lowering delegated to submodules.

Hygiene and macro expansion are fragile integration points. Label resolution explicitly models macro-definition ribs and parent contexts; incorrect changes can make labels visible or invisible across expansion boundaries. Source-map overwrites are another risk: some desugared allocations intentionally avoid reverse insertion to preserve user syntax mappings.

Pattern lowering depends on partial resolution and can trigger cycles in invalid code when checking constructor shapes. Or-pattern binding bookkeeping must keep binding IDs, modes, and problem flags consistent across alternatives.

Nested `impl Trait` handling is stateful through `outer_impl_trait`; changing when that flag is reset can accidentally reject allowed associated-type uses or accept invalid nested forms.

## Test/Build Signals

Useful signals are rust-analyzer `hir-def`, `hir-ty`, and IDE semantic tests that exercise body lowering, macro expansion, cfg stripping, pattern binding diagnostics, source-map navigation, async/gen functions, try blocks, `?`, `for` loops, and path/generic mapping. The adjacent path tests cover only the path segment mapping subset; this main lowerer needs broader fixture tests elsewhere in the crate. A build of the rust-analyzer crates is also important because small HIR shape changes can fail downstream exhaustiveness, pretty-printing, or type-inference assumptions.
