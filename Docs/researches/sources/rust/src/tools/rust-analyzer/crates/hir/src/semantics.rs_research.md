# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/semantics.rs

## Purpose

`semantics.rs` is the primary source-facing semantic API for the `hir` crate. It exposes `Semantics<'db, DB>` and `SemanticsImpl<'db>`, which let IDE-facing callers move between syntax trees, macro-expanded syntax, HIR definitions, scopes, types, path resolutions, macro expansions, unsafe-operation data, lint attributes, and source ranges.

The file is explicitly a facade: it imports `semantics::source_to_def::{SourceToDefCache, SourceToDefCtx, ChildContainer}` for syntax-to-definition lookup and `source_analyzer::{SourceAnalyzer, resolve_hir_path}` for expression/type/path analysis. It also owns caches that make repeated source, macro, and anonymous-const queries practical.

## Important APIs and Data Structures

Key public data types:

- `PathResolution` represents what an AST path resolved to: module definitions, locals, type/const params, `Self` type in impls, builtin attributes, tool modules, and derive helpers.
- `PathResolutionPerNs` carries independent type, value, and macro namespace results.
- `TypeInfo<'db>` wraps an original type and an optional adjusted type.
- `Semantics<'db, DB>` is the typed public wrapper around a database and `SemanticsImpl`.
- `SemanticsImpl<'db>` holds the actual database-facing implementation plus caches.
- `LintAttr` normalizes `allow`, `expect`, `warn`, `deny`, and `forbid`.
- `SemanticsScope<'db>` represents visible names and resolver state at a syntax node or offset.
- `VisibleTraits` wraps the traits visible in a scope.
- `ToDef` maps AST node types to semantic definitions through `SemanticsImpl`.

Important caches in `SemanticsImpl`:

- `s2d_cache: RefCell<SourceToDefCache<'db>>` caches syntax roots, file-to-module maps, macro expansion info, include! lookups, and child definition maps.
- `macro_call_cache` maps `InFile<ast::MacroCall>` to `MacroCallId` while descending through macro expansions.
- `signature_anon_consts_cache` maps signature/variant-field owners and expression roots to anonymous const inference bodies.

Major API groups:

- Parsing and file identity: `parse`, `parse_guess_edition`, `attach_first_edition`, `adjust_edition`, `parse_or_expand`, `hir_file_for`, `find_parent_file`, `module_definition_node`.
- Macro handling: `expand`, `expand_macro_call`, `expand_allowed_builtins`, `expand_attr_macro`, derive expansion/resolution helpers, speculative macro expansion, token/node descent through macro expansions.
- Syntax-to-def conversion: `to_*_def`, generic `to_def`, `to_def2`, `source`, `source_with_range`.
- Type and resolution queries: `type_of_expr`, `type_of_pat`, `type_of_type`, `resolve_path`, `resolve_path_per_ns`, `resolve_method_call`, operator desugar resolution, field/record-field resolution, range/await/try resolution.
- Scoping: `scope`, `scope_at_offset`, `SemanticsScope::process_all_names`, speculative scope resolution.
- Diagnostics and editor support: original ranges, diagnostics display ranges, unsafe-operation collection, rename-conflict detection, format args/asm template lookup, locals-used analysis, failed obligation dumping.

## Control Flow

Typical caller flow:

1. A caller constructs `Semantics::new` or `Semantics::new_dyn`.
2. The caller obtains syntax through `parse`, `parse_guess_edition`, `parse_or_expand`, `expand`, or another API that caches root syntax in `SourceToDefCache::root_to_file_cache`.
3. For syntax-based queries, `SemanticsImpl::find_file` finds the cached `HirFileId` for the syntax root and wraps the node/token in `InFile`.
4. Definition queries call `ToDef::to_def`, which delegates into `SourceToDefCtx` methods and child-by-source maps.
5. Semantic analysis calls `analyze`, `analyze_no_infer`, or `analyze_with_offset_no_infer`.
6. `analyze_impl` asks `SourceToDefCtx::find_container` for the nearest semantic container and constructs a `SourceAnalyzer` for body, signature, variant fields, generic definition, or module resolver.
7. High-level methods then call `SourceAnalyzer` to resolve types, paths, methods, fields, record fields, format arguments, missing fields, or unsafe operations.

Macro descent is a central control path. `descend_into_macros_impl` maps a token range down through include expansions, attribute macro expansions, derive pseudo-expansions, derive helper expansions, function-like macro calls, eager expansions, and macro-file parents. It uses expansion span maps from `SourceToDefCache::get_or_insert_expansion` and avoids duplicate processing by filtering tokens contained by already-processed macro input ranges.

Source mapping in the opposite direction uses APIs such as `original_range`, `original_range_opt`, `original_ast_node`, and `original_syntax_node_rooted`, which rely on `InFile`/`InRealFile` mapping helpers and cache the original roots they recover.

## Dependencies

Visible direct dependencies include:

- `base_db` for crate lists, release channels, and toolchain channel checks.
- `hir_def` for definition ids, expression stores, resolvers, name resolution maps, bodies, paths, module origins, and type refs.
- `hir_expand` for file ids, macro ids, macro expansion, span/file mapping, attributes, builtin macro kinds, and macro path helpers.
- `hir_ty` for inference results, adjustments, unsafe diagnostics, anonymous consts, trait solver interner, and proof-tree dumping.
- `syntax` for AST nodes/tokens, text ranges, syntax kinds, traversal, and AST traits.
- `source_analyzer.rs` for `SourceAnalyzer` and lower-level HIR path resolution.
- `semantics/source_to_def.rs` for source-to-definition mapping context and cache.
- `semantics/child_by_source.rs` indirectly through `SourceToDefCtx`.

The file is tightly coupled to `HirDatabase`; nearly every public semantic query ultimately requires database access.

## Integration Points

This file is the main integration point for IDE features that start with syntax:

- Go-to-definition and hover use `to_def`, `resolve_path`, `resolve_macro_call`, `source`, and type APIs.
- Completion and assists use `scope`, `scope_at_offset`, `SemanticsScope`, visible traits, speculative resolution, record missing/matched fields, and locals-used analysis.
- Macro navigation and expansion views use `expand_*`, `descend_into_macros*`, derive-helper APIs, and original-range mapping.
- Diagnostics and code actions use unsafe-operation APIs, diagnostics display ranges, failed-obligation proof tree output, and `is_inside_unsafe`.
- Rename uses `rename_conflicts` and resolver rename-conflict checks.
- Formatting template navigation uses `check_for_format_args_template*`, `as_format_args_parts`, and asm template helpers.

The `ToDef` implementations at the bottom are the bridge from concrete `syntax::ast` node types into public HIR wrapper types.

## Risks

- `find_file` panics if a syntax node did not come from, or was not cached by, this `Semantics` instance. Callers must not mix arbitrary syntax roots into an existing `Semantics`.
- Macro descent is complex and contains explicit FIXME notes for derive-plus-attribute ordering, inner attribute ranges, `cfg_attr`, callback behavior for multiple derive helpers, and opaque contexts. Changes here can affect many IDE features.
- Several APIs are marked as needing redesign, including offset-with-descend helpers and old format-args template APIs.
- Some mappings are intentionally imprecise because the same source can belong to multiple crates, cfg states, include expansions, or macro contexts.
- `source` bypasses the parse cache according to a FIXME, which can matter for consistency/performance.
- Type adjustments and substitutions include FIXME/HACK comments for unknown mutability, lifetimes, trait environment API shape, and method-substitution shortcuts.
- `hir_file_to_module_defs` explicitly questions inline modules in macro expansions.
- Anonymous-const inference routing depends on expression roots and cached maps; incorrect owner classification can lead to missing type information.

## Test and Build Signals

There are no inline test modules in this file. Build-time coverage comes from strong Rust type checking across many public APIs, trait bounds such as `ToDef`, `HasSource`, and `AstNode`, and database query signatures.

Runtime/debug signals include:

- `debug_assert!` for format string offsets.
- `assert_contains_node` and `find_file` panic diagnostics for invalid syntax/database usage.
- `tracing::info_span!` calls in analysis, macro descent, and source-to-def paths.
- `always!` checks for unsafe block assumptions.
- JSON proof-tree generation through `get_failed_obligations`.

Likely external tests are IDE/navigation/completion/macro tests elsewhere in the rust-analyzer workspace, not in this file.
