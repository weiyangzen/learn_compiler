# Research: sources/rust/library/alloc/src/collections/btree/set.rs

## Purpose
This file implements the public `BTreeSet` collection as a thin wrapper around `BTreeMap<T, SetValZST, A>`. It exposes constructors, membership operations, insertion/removal, range and set-algebra iterators, trait impls, allocator-aware construction, extract/retain behavior, and unstable cursor APIs.

## Important APIs/Data Structures
- `BTreeSet<T, A>` stores `map: BTreeMap<T, SetValZST, A>`.
- Iterator wrappers include `Iter`, `IntoIter`, `Range`, `Difference`, `SymmetricDifference`, `Intersection`, `Union`, and `ExtractIf`.
- `DifferenceInner` and `IntersectionInner` choose between stitching ordered iterators, probing the other set, yielding a direct answer, or iterating all elements.
- Stable methods include `new`, `range`, `difference`, `symmetric_difference`, `intersection`, `union`, `contains`, `get`, `insert`, `replace`, `remove`, `take`, `retain`, `append`, `split_off`, `iter`, `len`, and `is_empty`.
- Unstable APIs include allocator construction, set entries, `extract_if`, and BTree cursors.
- Cursor wrappers `Cursor`, `CursorMut`, and `CursorMutKey` adapt map cursor APIs to key-only set semantics.

## Control Flow
Most basic methods delegate directly to the internal map and discard or synthesize the zero-sized value. Set algebra is lazy: `union` and `symmetric_difference` use `MergeIterInner`; `difference` and `intersection` inspect min/max and size ratios to choose fast paths. Construction from iterators/arrays collects, stable-sorts, then bulk-builds a map from sorted keys paired with `SetValZST`.

Mutation operations call map equivalents. `insert` succeeds when `map.insert` returns no old value. `replace` swaps the stored key while preserving set uniqueness. `retain` is implemented by `extract_if` with a negated predicate. Operator overloads build new sets from sorted lazy set-algebra iterators and reuse the allocator clone.

Cursor APIs delegate to map cursors and map `(key, value)` pairs to keys. Checked insertions return `UnorderedKeyError`; unchecked cursor insertion requires callers to preserve set ordering and uniqueness.

## Dependencies
The file depends heavily on `map.rs`, `merge_iter.rs`, `set_val.rs`, core traits, allocator APIs, and `Vec` for bulk collection. The `entry` submodule provides unstable set entry wrappers. Internal BTree node/search/navigation logic is accessed through `BTreeMap`.

## Integration Points
This is the public set facade for all lower BTree internals. `set/entry.rs` extends it with entry APIs. `set/tests.rs` validates its user-visible behavior. `search.rs` uses `SetValZST` detection to select set-specific range panic messages.

## Risks
The wrapper must never expose the internal value type or accidentally behave like `BTreeMap<T, ()>`. Set algebra size hints and fast paths must remain conservative and ordered. Cursor mutable-key APIs can violate set invariants if used unsafely. `FromIterator` and `From<[T; N]>` stable sorting plus bulk build must drop duplicates correctly while preserving the documented behavior.

## Test/Build Signals
`set/tests.rs` is the primary local signal. Additional signals should include doctests, allocator API tests, cursor feature tests, trait bound/auto-trait checks, and map tests because almost all structural behavior is delegated to `BTreeMap`.
