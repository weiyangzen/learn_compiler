# Research: sources/rust-bindgen/bindgen/ir/context.rs

## Purpose
`context.rs` owns bindgen's global IR state while parsing Clang cursors and while preparing the frozen graph for code generation. It allocates item IDs, tracks resolved types/modules/template parameters, records includes and macros, resolves delayed type references, computes allowlisting/codegen sets, and runs the fixpoint analyses that later codegen queries for sizedness, vtables, destructors, template usage, float presence, and derivability.

## Important APIs/data structures
- `ItemId` is the base graph identifier. The `item_id_newtype!` macro defines checked wrappers `TypeId`, `ModuleId`, `VarId`, and `FunctionId`, plus checked, expected, and unchecked conversion helpers on `ItemId`.
- `BindgenContext` stores `items: Vec<Option<Item>>`, type/module/type-parameter maps, current/root module IDs, semantic parent overrides, the partial parsing stack, macro/include/dependency state, options, translation units, generated helper flags, allowlist/codegen sets, replacement mappings, and analysis result caches.
- `TypeKey` keys the resolved type cache by Clang USR or canonical declaration cursor.
- `AllowlistedItemsTraversal` wraps `ItemTraversal` and filters blocklisted items.
- `ItemResolver` provides configurable resolution through `ResolvedTypeRef` and `Alias` chains while protecting against cycles.
- `PartialType` records an allocated-but-not-yet-inserted item ID for recursion detection while parsing a type.

## Control flow
- `BindgenContext::new` builds a Clang translation unit, target info, root module item, initial dependencies, and empty caches.
- Parsing code allocates IDs through `next_item_id`, inserts items through `add_item`/`add_type_param`, attaches items to modules, records type declarations, and uses `currently_parsed_types` to avoid infinite recursion.
- Type lookup first checks `builtin_or_resolved_ty`; unresolved references are collected and later rewritten by `resolve_typerefs`.
- `gen` is the phase transition. It sets `in_codegen`, resolves type refs, computes bitfield units, applies replacements, assigns generated anonymous field names, performs debug assertions, computes allowlisted/codegen items, and then runs all IR analyses before invoking the codegen callback.
- Template instantiation is handled by `instantiate_template`, which reconstructs template arguments from Clang AST children, creates nested instantiation items when needed, and rejects unsupported const-value template arguments.
- Namespace parsing goes through `module`, `tokenize_namespace`, and `with_module`, preserving inline namespace metadata and current-module scope.

## Dependencies
This file depends on nearly every IR layer: analysis modules, `derive`, `function`, `int`, `item`, `item_kind`, `module`, `template`, traversal, and `ty`. External project dependencies include Clang wrappers, `BindgenOptions`, codegen errors, diagnostics/timing, hash collection aliases, `proc_macro2`, and `quote`.

## Integration points
- `Item::parse`, `Item::from_ty`, `Type::from_clang_ty`, `Function::parse`, `Module::parse`, and variable parsing call into the context to allocate IDs, resolve existing declarations, and insert items.
- Codegen queries `allowlisted_items`, `codegen_items`, `lookup_*` analysis methods, helper-type flags, `trait_prefix`, `wrap_unsafe_ops`, and naming/blocklist option checks.
- Parse callbacks are used for include reporting, blocklisted trait behavior, and generated names/link names through option access.
- Traversal and analysis modules rely on the graph invariants established here: all items have stable IDs, type refs are resolved before codegen, and module children contain emitted descendants.

## Risks
- Many methods assert `in_codegen_phase`; calling naming, opacity, or analysis lookup APIs too early can panic.
- Template handling depends on fragile libclang AST shapes and explicitly gives up on const-value template arguments.
- Some insertions bypass `add_item` validation for template instantiations, so graph consistency depends on careful manual module insertion.
- The `items` vector temporarily contains `None` for allocated IDs and loaned items; resolving those IDs at the wrong time panics.
- Replacement processing rewrites parents and module membership, making it sensitive to stale cached paths or missing module children.
- Optional analysis maps are only initialized when corresponding derive options are enabled, but lookup helpers unwrap them; option/lookup sequencing must remain aligned.

## Test/build signals
- `debug_assert!` and feature-gated `__testing_only_extra_assertions` validate dangling references and module membership.
- Phase timers (`timer`) expose parse/codegen preparation performance.
- Warnings surface unknown calling conventions, unresolved type refs, unsupported template argument shapes, duplicate replacements, and unused allowlist regexes.
- The main behavioral signal is successful `BindgenContext::gen`, since it exercises typeref resolution, graph freezing, allowlist construction, and all analysis setup before codegen.
