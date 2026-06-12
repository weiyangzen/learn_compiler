# Research: sources/valgrind/helgrind/hg_wordset.h

## Purpose

`hg_wordset.h` declares Helgrind's opaque WordSet interface: a universe of immutable sets of machine words, where each distinct set is represented by a small integer ID. It is the public contract for creating a `WordSetU`, interning and querying `WordSet` values, retrieving payloads for iteration, printing/debugging sets, and explicitly retiring set IDs with `HG_(dieWS)()`.

The header documents that `WordSet` numbers are allocated as small integers and that 0 represents the empty set in practice. It also explicitly warns that retiring sets can create dangling references because IDs may later be recycled.

## Important APIs and Data Structures

- Opaque types: `WordSetU` is an opaque universe object and `WordSet` is an opaque `UInt` index meaningful only within that universe.
- Universe lifecycle APIs: `HG_(newWordSetU)()`, `HG_(deleteWordSetU)()`, `HG_(cardinalityWSU)()`, and `HG_(ppWSUstats)()`.
- Set construction and algebra APIs: `HG_(emptyWS)()`, `HG_(addToWS)()`, `HG_(delFromWS)()`, `HG_(unionWS)()`, `HG_(intersectWS)()`, `HG_(minusWS)()`, `HG_(doubletonWS)()`, and `HG_(singletonWS)()`.
- Query APIs: `HG_(isEmptyWS)()`, `HG_(isSingletonWS)()`, `HG_(anyElementOfWS)()`, `HG_(cardinalityWS)()`, `HG_(elemWS)()`, `HG_(isSubsetOf)()`, `HG_(plausibleWS)()`, and `HG_(saneWS_SLOW)()`.
- Debug and iteration APIs: `HG_(ppWS)()` prints a set, and `HG_(getPayloadWS)()` returns the internal `UWord*` payload plus count.
- Retirement API: `HG_(dieWS)()` marks a set unused so its memory and numeric ID can be reclaimed.

## Control Flow

A caller first allocates a universe with `HG_(newWordSetU)()`, supplying allocator and deallocator callbacks plus an operation cache size. The caller obtains `WordSet` IDs by starting from `HG_(emptyWS)()` or by using construction/algebra calls such as `singletonWS()`, `addToWS()`, and `unionWS()`.

Set operations are functional from the caller's perspective: adding, deleting, intersecting, subtracting, or unioning returns a `WordSet` ID for the resulting set instead of mutating the input ID. Queries and `getPayloadWS()` operate on a given universe/ID pair.

When a caller knows a set ID is no longer referenced, it may call `HG_(dieWS)()` to allow reclamation. After that point the caller must not keep using the old ID or any payload pointer previously obtained for it, because the implementation may recycle the ID or free/reallocate the backing vector.

## Dependencies

The header assumes Valgrind/Helgrind base types are already available, including `UInt`, `UWord`, `Word`, `SizeT`, `Bool`, and `HChar`. It uses the `HG_()` naming macro convention from Helgrind headers and expects allocator callbacks compatible with Valgrind-style allocation signatures.

The implementation dependency is `hg_wordset.c`, but callers only see opaque IDs and the declared functions. The header itself does not expose the internal finite-map or vector representation.

## Integration Points

Helgrind's main tool code uses this interface to represent sets of `Lock*` values for each thread's held locks and for lock-order graph predecessor/successor sets. The API is suitable for other Helgrind modules that need canonical, shareable sets of word-sized values without owning the payload storage.

`HG_(getPayloadWS)()` is the high-speed integration point for callers that need to iterate all members without an iterator object. `HG_(ppWSUstats)()` integrates with Helgrind stats output, and `HG_(plausibleWS)()`/`HG_(saneWS_SLOW)()` provide defensive checks for debugging.

## Risks

The header's main risk is lifetime misuse. `WordSet` is a plain integer, so stale IDs, wrong-universe IDs, and IDs used after `HG_(dieWS)()` cannot be prevented by the type system. The implementation can catch some cases with assertions, but recycled IDs can turn a stale reference into a valid reference to the wrong set.

`HG_(getPayloadWS)()` exposes implementation-owned memory. Callers must treat it as read-only and temporary; retaining it across `dieWS()` or other operations that may reclaim the set can create a real dangling pointer.

`HG_(cardinalityWSU)()` includes dead sets in the universe count, so it is not a live-set count. Code using it for sizing or diagnostics must understand that distinction.

`HG_(isSubsetOf)()` is declared as returning `WordSet`, although it behaves as a boolean predicate in the implementation. Callers should treat the returned value as truth-like and avoid assuming it is a set ID.

## Test and Build Signals

Build signals include successful inclusion wherever Valgrind base types and `HG_()` naming macros are available, with no need for callers to know the internal `WordSetU` layout. ABI stability depends on keeping `WordSetU` opaque and preserving `WordSet` as a small integer ID.

Behavioral test signals include empty-set ID availability, correct immutable set algebra, correct payload count and contents from `getPayloadWS()`, useful stats output, and assertion-backed detection of implausible or wrong-universe IDs during debug runs.

Lifecycle tests should specifically exercise `HG_(dieWS)()` warnings from the contract: use after death, ID recycling, repeated death, and payload pointer invalidation. Integration tests should cover Helgrind lockset and lock-order graph use, where many short-lived sets stress cache behavior and reclamation.
