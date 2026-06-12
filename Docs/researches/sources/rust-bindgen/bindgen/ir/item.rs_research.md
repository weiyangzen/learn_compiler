# Research: sources/rust-bindgen/bindgen/ir/item.rs

## Purpose
`item.rs` defines bindgen's core IR graph node, common item traits, naming logic, graph tracing behavior, opacity/analysis adapters, and the main cursor/type parsing entry points. It is the bridge between Clang parsing, graph identity, canonical Rust names, allowlist/blocklist paths, and codegen-facing item metadata.

## Important APIs/data structures
- Traits: `ItemCanonicalName`, `ItemCanonicalPath`, `IsOpaque`, `HasTypeParamInArray`, and `ItemAncestors`.
- `ItemAncestorsIter` walks parent IDs up to the implicit root module and optionally checks cycles under extra assertions.
- `Item` stores ID, local/child IDs, cached canonical name and allowlist path, comment, annotations, parent ID, `ItemKind`, and source location.
- `ItemSet` is a `BTreeSet<ItemId>` used for deterministic item collections.
- `NameOptions` controls whether canonical naming includes namespace prefixes and user callback mangling.
- `UserMangled` separates internal allowlist/blocklist paths from user-renamed generated names.

## Control flow
- `Item::parse` validates a cursor, extracts comments/annotations, tries parsing `Module`, `Function`, and `Var` before types, then parses the cursor type, handles definitions with semantic parents, recurses for linkage/unexposed declarations, records include dependencies, and warns on unhandled cursors.
- `Item::from_ty_or_ref` and `from_ty_or_ref_with_id` allocate an ID and either reuse a builtin/resolved type, insert an `UnresolvedTypeRef`, or resolve directly after typerefs have been collected.
- `Item::from_ty_with_id` handles unexposed/associated types, function-local opaque types, annotations/replacements, resolved or builtin types, partial-type recursion, `Type::from_clang_ty`, recursive AST child visits, and fallback template parameter parsing.
- `Item::type_param` identifies named template type parameters from several Clang cursor patterns and interns them in the context.
- Naming flows through `name_target`, `base_name`, `real_canonical_name`, `compute_path`, and `canonical_name`, with special handling for aliases, resolved refs, template instantiations, anonymous items, C naming, namespaces, inline namespaces, overloads, and annotations.
- `Trace for Item` forwards graph edges to type, function signature, or var type traces but deliberately avoids module-child edges.

## Dependencies
This file depends on codegen enum/alias variation constants, analysis traits, annotations, compound types, context IDs and `PartialType`, derive traits, DOT attributes, functions, item kinds, modules, template traits, traversal, types, Clang wrappers, parse traits, callbacks, `BTreeSet`, cells/caches, formatting, I/O, and `OnceLock`.

## Integration points
- `context.rs` calls item parsing/insertion routines and relies on item paths, opacity, top-level checks, and codegen enablement for allowlisting.
- `Type`, `Function`, `Module`, and `Var` parsing all surface through `ItemKind`.
- Codegen uses `canonical_name`, `namespace_aware_canonical_path`, `comment`, `codegen_depth`, `must_use`, `alias_style`, `full_disambiguated_name`, and item kind accessors.
- Analysis modules use `Trace`, `IsOpaque`, `HasVtable`, `Sizedness`, `HasTypeParamInArray`, and template parameter adapters implemented here.
- Parse callbacks influence generated item names through `real_canonical_name`.

## Risks
- Many naming and blocklist APIs require codegen phase and will assert or depend on caches that are initialized only after `BindgenContext::gen`.
- The parser relies on ordering: functions and vars must be attempted before types.
- Recursive type parsing uses allocated IDs before insertion; resolving these prematurely can panic or return incomplete data.
- Template parameter detection is a pattern-matching workaround for libclang limitations and can miss unusual cursor shapes.
- Cached names/paths must not be computed before replacements and final graph mutations are complete.
- Some source snippets show duplicated lines, so syntax/build validation is important before relying on this exact checkout.

## Test/build signals
- There are no local unit tests.
- Feature-gated extra assertions catch ancestor cycles and dangling/module membership issues indirectly.
- Good signals include successful parsing/codegen of nested anonymous types, templates, replacements, namespaces, overloaded methods, include directives, and blocklist/allowlist combinations.
