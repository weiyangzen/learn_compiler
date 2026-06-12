# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/source_analyzer.rs

## Purpose

`source_analyzer.rs` provides `SourceAnalyzer<'db>`, a source-oriented wrapper around HIR resolvers, expression stores, source maps, and inference results. It exists for IDE needs rather than HIR construction. Given a source position/container selected by `SemanticsImpl`, it answers questions about types, paths, fields, methods, scopes, record fields, unsafe macro calls, format strings, asm templates, and operator desugarings.

The file also exposes helper functions for resolving lowered HIR paths and computing hygiene from macro-expanded source.

## Important APIs and Data Structures

Primary type:

- `SourceAnalyzer<'db>` contains:
  - `file_id: HirFileId`
  - `resolver: Resolver<'db>`
  - `body_or_sig: Option<BodyOrSig<'db>>`
  - `infer_body: Option<InferBodyId>`

Container state:

- `BodyOrSig<'db>` has three variants:
  - `Body` for `DefWithBodyId`, with `Body`, `BodySourceMap`, and optional `InferenceResult`.
  - `VariantFields` for `VariantId`, with `ExpressionStore`, source map, and optional inference.
  - `Sig` for `GenericDefId`, with generic params, expression store/source map, and optional inference.

Constructor groups:

- `new_for_body` / `new_for_body_no_infer`
- `new_generic_def` / `new_generic_def_no_infer`
- `new_variant_body`
- `new_for_resolver`

Major query groups:

- Store/source map access: `def`, `store`, `store_sm`, `expr_id`, `pat_id`, `type_id`, `binding_id_of_pat`.
- Type queries: `type_of_type`, `type_of_expr`, `type_of_pat`, `type_of_binding_in_pat`, `type_of_self`, `expr_adjustments`, `pattern_adjustments`, `binding_mode_of_pat`.
- Call and operator resolution: `resolve_method_call*`, `resolve_expr_as_callable`, `resolve_await_to_poll`, `resolve_prefix_expr`, `resolve_index_expr`, `resolve_bin_expr`, `resolve_try_expr`.
- Field and record resolution: `resolve_field*`, `resolve_record_field`, `resolve_record_pat_field`, `resolve_offset_of_field`, `resolve_variant`, missing/matched record field helpers.
- Path resolution: `resolve_path`, `resolve_hir_path_per_ns`, free functions `resolve_hir_path`, `resolve_hir_path_as_attr_macro`, `resolve_hir_path_`, `resolve_hir_value_path`, `resolve_hir_path_qualifier`.
- Template support: `resolve_offset_in_format_args`, `resolve_offset_in_asm_template`, `as_format_args_parts`, `as_asm_parts`.
- Miscellaneous: `resolve_bind_pat_to_const`, `resolve_use_type_arg`, `is_unsafe_macro_call_expr`, `name_hygiene`.

## Control Flow

Analyzer construction:

1. `SemanticsImpl::analyze_impl` finds a `ChildContainer`.
2. For body containers, `new_for_body_` loads `Body::with_source_map`, expression scopes, optional inference, and derives a resolver with `resolver_for_scope`.
3. For generic definitions, `new_generic_def_` loads `GenericParams::with_source_map`, expression scopes, and optionally resolves the anonymous const inference body for the source expression.
4. For variant fields, `new_variant_body` reads field source maps and similarly finds the anonymous const inference body if needed.
5. For module-only contexts, `new_for_resolver` stores only the resolver and file id.

Scope selection:

- `scope_for` walks source ancestors, including macro ancestors, looking for an expression whose HIR id has a scope.
- `scope_for_offset` searches expression scopes by source range and picks the smallest containing range.
- `adjust` handles completion-like positions outside a precise expression by choosing an inner child scope.

Type queries:

1. Source AST is converted to an expression, pattern, or type-ref id through `ExpressionStoreSourceMap`.
2. The optional `InferenceResult` is required for most type queries.
3. Raw solver types are wrapped as public `Type<'db>` with the current resolver.
4. Adjusted/coerced types are recovered from expression or pattern adjustments when available.

Path resolution:

1. `resolve_path` first checks inference-backed special cases: associated function/const resolutions, enum variant resolutions in expressions/patterns/record literals, and value-namespace preference for path expressions.
2. It lowers AST paths with `ExprCollector`.
3. Qualifier contexts such as use-tree qualifiers and parent path qualifiers use `resolve_hir_path_qualifier`.
4. Attribute contexts prioritize builtin attributes, derive helpers, attr macros, and tool modules.
5. Visibility contexts resolve only qualifier-like module/type paths.
6. General paths call `resolve_hir_path_`, which tries type, value, item, and macro namespaces according to context and can also return substitutions for final expression/pattern resolutions.

Operator/desugaring resolution:

- Range expressions/patterns map syntax shape and `new_range` feature state to lang-item structs.
- Await, prefix, index, binop, and try expressions map operand types to lang-item traits/functions and then call trait-impl lookup helpers.
- Method/const resolution can resolve trait items to concrete impl items via `lookup_impl_method` or `lookup_impl_const`.

Record/field flow:

- Field expressions use inference field resolution and can fall back to method resolution.
- Record expression/pattern fields use variant resolution plus field types instantiated with the inferred substitution.
- Missing/matched field helpers delegate to diagnostics helpers or local helper functions and then wrap field ids and instantiated types.

## Dependencies

Direct dependencies include:

- `hir_def` for definitions, expression stores, source maps, scopes, resolver APIs, generic params, body/pattern/expression HIR, lang items, and type refs.
- `hir_ty` for inference, type lowering, adjustments, diagnostics helpers, method resolution, trait solver types, normalization, and trait environments.
- `hir_expand` for `HirFileId`, `InFile`, names, and module paths.
- `syntax` for AST node classes and text ranges.
- `rustc_type_ir` and `hir_ty::next_solver` for solver-level type inspection and instantiation.
- `SemanticsImpl` for anonymous const inference body lookup during analyzer construction.
- `semantics::{PathResolution, PathResolutionPerNs}` for public result wrapping.

## Integration Points

`SourceAnalyzer` is used by `semantics.rs` as the implementation engine for most high-level semantic queries:

- Type display/hover and inlay hints use type APIs.
- Go-to-definition and rename use path, field, local, method, and record-field resolution.
- Completion uses scope selection, `resolve_use_type_arg`, visible trait behavior through the outer `SemanticsScope`, missing field computation, and speculative path behavior.
- Diagnostics and assists use unsafe macro detection, missing/matched fields, operator desugaring targets, and format/asm template mappings.
- Macro-aware source traversal in `semantics.rs` feeds `InFile` syntax to this analyzer, and this file feeds back through `name_hygiene` for macro-context-aware path resolution.

## Risks

- Many APIs return `None` if inference is absent. Callers using `analyze_no_infer` must avoid type-dependent methods.
- Path resolution is context-sensitive and complicated; small changes can affect attributes, derive helpers, use qualifiers, primitive-type-vs-module conflicts, associated items, and substitutions.
- Several substitution paths use documented HACKs assuming method substitutions coincide with trait substitutions for lang-item operators.
- `type_of_type` has a FIXME about lifetime elision behavior and diagnostic impact.
- `resolve_path` notes that collecting/lowering paths could be improved and that substitutions for partial paths are too complex to expose.
- Derive helper resolution notes that multiple derives can have the same helper.
- `scope_for_offset` and `adjust` have FIXME notes for macro and attribute expansion handling.
- Scope selection during completion is heuristic when the cursor is outside a precise expression.
- Offset-of-field resolution performs structural normalization and walks nested field chains; enum variant and field transitions must remain synchronized with inferred substitutions.
- Unsafe macro detection depends on source maps for macro-expanded expressions and can miss cases if macro expansion source mapping is absent.

## Test and Build Signals

There are no inline tests in this file. Build signals are strong because the code bridges many typed layers: AST nodes, expression-store ids, inference ids, solver types, definition ids, and public wrapper types.

Runtime/debug signals include:

- `debug_assert!` checks that offset-based analyzers receive an offset within the requested node.
- `never!` in `resolve_offset_of_field` marks an impossible state when walking child `NameRef`s of `OffsetOfExpr`.
- Numerous `Option` returns provide graceful failure for missing inference, source maps, unsupported syntax, or unresolved paths.

External tests likely cover this through IDE feature suites for completion, hover, go-to-definition, record-field assists, operator resolution, macro navigation, format string support, and unsafe diagnostics.
