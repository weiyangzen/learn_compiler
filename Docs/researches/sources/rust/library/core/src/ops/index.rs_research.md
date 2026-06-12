# Research: sources/rust/library/core/src/ops/index.rs

## Purpose

`index.rs` defines the immutable and mutable indexing traits behind `container[index]` syntax. It provides the language hooks that let user types participate in indexing while returning references to indexed output.

## Important APIs/Data Structures

- `Index<Idx: ?Sized>` lang-item trait with associated `Output: ?Sized`.
- `Index::index(&self, Idx) -> &Self::Output`, marked `#[track_caller]`.
- `IndexMut<Idx: ?Sized>` lang-item trait extending `Index<Idx>`.
- `IndexMut::index_mut(&mut self, Idx) -> &mut Self::Output`, also `#[track_caller]`.
- Diagnostics for non-indexable types and special notes for string mutable indexing attempts.

## Control Flow

Immutable indexing desugars to `*container.index(index)` when the expression is used as an immutable place or value. Mutable indexing desugars to `*container.index_mut(index)` when a mutable place is required, such as assignment. Both methods return references, allowing the final dereference to produce the indexed place. Implementations may panic, commonly on out-of-bounds indices, and `track_caller` preserves the caller location for those panics.

## Dependencies

This file has no explicit imports. It depends on compiler lang-item handling, indexing expression lowering, const trait support for `const_index`, and diagnostic infrastructure.

## Integration Points

`ops::mod.rs` reexports `Index` and `IndexMut`. Slice, array, string, map, and custom container APIs implement these traits in other modules. The compiler uses them for `[]` syntax and for place expression rules that distinguish reads from writes.

## Risks

Indexing returns references, so implementors must not return references to temporaries or violate aliasing. `IndexMut` must preserve exclusive access to the selected element. Panic locations are user-facing and should remain tied to the indexing call site. String indexing diagnostics are important because byte-versus-character indexing is a common source of confusion.

## Test/Build Signals

Signals include tests for immutable and mutable indexing desugaring, custom index types, unsized `Output`, out-of-bounds panic caller locations, const indexing gates, and UI diagnostics for indexing unsupported types or mutably indexing strings.
