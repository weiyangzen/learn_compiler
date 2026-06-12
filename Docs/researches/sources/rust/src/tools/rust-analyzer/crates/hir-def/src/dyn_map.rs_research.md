# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/dyn_map.rs

## Purpose

This file implements `DynMap`, a heterogeneous map container used to associate many different AST pointer key types with many different HIR IDs without parameterizing the container itself. It is primarily used as a typed index from syntax nodes to definition IDs during item-tree or lowering passes.

## Important APIs/Data Structures

- `Key<K, V, P>` is a zero-sized typed key identifying one submap inside a `DynMap`.
- `Policy` abstracts how a key/value pair is inserted, retrieved, and checked for emptiness.
- The default policy `(K, V)` stores an `FxHashMap<K, V>` for hashable keys.
- `DynMap` wraps `stdx::anymap::Map`, which stores submaps by concrete type.
- `KeyMap<KEY>` is a transparent wrapper that exposes `insert`, `get`, and `is_empty` for a specific `Key`.
- `keys` defines many crate-specific AST pointer keys such as `FUNCTION`, `STRUCT`, `ENUM_VARIANT`, `RECORD_FIELD`, `MACRO_CALL`, `ATTR_MACRO_CALL`, and `DERIVE_MACRO_CALL`.
- `AstPtrPolicy` stores `AstPtr<AST>` keys with identity-less AST pointer comparison.

## Control Flow

Callers create or receive a `DynMap` and index it with one of the typed constants from `keys`. `Index` and `IndexMut` transmute `&DynMap` or `&mut DynMap` to a `KeyMap` view, relying on `#[repr(transparent)]`. `KeyMap::insert` delegates to the key's `Policy`, which creates the concrete `FxHashMap` submap in the anymap on first use. `KeyMap::get` looks up the typed submap and then the typed key.

The `keys` module binds concrete AST node pointer types to HIR IDs. The derive macro key is more complex and maps an `ast::Meta` pointer to the derive attribute id, derive macro call id, and a boxed list of actual derive macro calls or builtin derive impl ids.

## Dependencies

The module depends on `stdx::anymap::Map`, `rustc_hash::FxHashMap`, `syntax::{ast, AstNode, AstPtr}`, `hir_expand::{MacroCallId, attrs::AttrId}`, `either::Either`, and many crate-local ID types for definitions, fields, generic params, and macros.

## Integration Points

- Item-tree construction and source mapping can store typed AST-to-ID associations without a large enum or many separate fields.
- Macro lowering uses keys for regular macro calls, attribute macro calls, and derive macro calls.
- Consumers get compile-time type checking from `Key` constants while sharing one runtime `DynMap`.

## Risks

- The `Index` and `IndexMut` impls use unsafe `transmute`; `KeyMap` must remain a transparent wrapper over `DynMap`.
- Any two keys with the same `K`, `V`, and `P` types share the same submap type, so each logical mapping must have a unique type combination or intentionally share.
- `AstPtrPolicy` relies on stable identity-less AST pointer semantics, not syntax-node object identity.
- There is no removal API, so maps are append/build-oriented.

## Test/Build Signals

There are no local tests. Type safety is mostly compile-time through `Key` constants and `Policy` impls. Runtime behavior is covered indirectly by item-tree, macro, source-map, and HIR lookup tests that depend on AST-to-ID mappings.
