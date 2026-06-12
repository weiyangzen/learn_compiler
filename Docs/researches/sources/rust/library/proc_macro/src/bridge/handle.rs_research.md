# Research: sources/rust/library/proc_macro/src/bridge/handle.rs

## Purpose
Implements handle allocation stores that map compact client-visible handles to server-owned token streams and interned spans.

## Important APIs/Data Structures
Defines `Handle = NonZero<u32>`, `OwnedStore<T>` for move-out handles, and `InternedStore<T>` for copyable interned handles. `OwnedStore` combines an `AtomicU32` counter with a `BTreeMap<Handle, T>`, while `InternedStore` layers an `FxHashMap<T, Handle>` over owned storage to deduplicate equal values.

## Control Flow
Owned storage allocates a new handle for each value and later `take`s the value by handle. Interned storage reuses handles for equal values and can copy values back by handle. Indexing allows borrowed lookup for token stream references.

## Dependencies
Depends on `NonZero<u32>`, `AtomicU32`, relaxed atomic increments, `BTreeMap`, `FxHashMap`, and hashing/equality for interned values.

## Integration Points
Used by `server.rs::HandleStore` to manage `TokenStream` ownership and `Span` interning across RPC messages.

## Risks
Handle counters must not collide while live. Owned handles must be consumed exactly once when transferred back. Interned handles rely on `Eq + Hash` consistency for span values.

## Test/Build Signals
Indirect proc_macro tests cover handle allocation through token stream clone/drop, span operations, and repeated RPC calls. Handle bugs surface as wrong spans, missing token streams, or panics during decode.
