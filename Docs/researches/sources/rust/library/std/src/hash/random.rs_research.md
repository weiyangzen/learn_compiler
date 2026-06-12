# Research: sources/rust/library/std/src/hash/random.rs

## Purpose

`random.rs` defines the default randomized hasher state used by hash maps and hash sets. It keeps `RandomState` and `DefaultHasher` outside `collections` while not exposing this internal module path directly outside `std`.

## Important APIs/Data Structures

- `RandomState { k0, k1 }` stores the two `u64` keys used to seed `SipHasher13`.
- `RandomState::new()` creates per-thread cached random keys via `hashmap_random_keys()` and increments `k0` for each state on the thread.
- `impl BuildHasher for RandomState` creates `DefaultHasher(SipHasher13::new_with_keys(k0, k1))`.
- `DefaultHasher(SipHasher13)` wraps the actual hasher implementation and forwards `write`, `write_str`, and `finish`.
- `DefaultHasher::new()` and `Default` use fixed zero keys for standalone default hasher construction.
- `Debug for RandomState` hides keys with `finish_non_exhaustive()`.

## Control Flow

`RandomState::new()` initializes a thread-local `Cell<(u64, u64)>` on first use from OS randomness. Each call reads the cached keys, stores `(k0 + 1, k1)` back with wrapping arithmetic, and returns the previous pair. Hash map construction then calls `build_hasher`, which creates a `DefaultHasher` seeded with that state's keys.

Standalone `DefaultHasher::new()` bypasses random state and constructs a SipHasher with `(0, 0)` keys. The `Hasher` implementation delegates writes and finalization to the wrapped `SipHasher13`.

## Dependencies

The file depends on `BuildHasher`, `Hasher`, and `SipHasher13` from the parent hash module, `crate::sys::random::hashmap_random_keys` for initial entropy, `thread_local!`, `Cell` for mutable thread-local cache state, and `fmt` for debug output.

## Integration Points

`RandomState` is the default build hasher used by `HashMap` and related collections. `DefaultHasher` is the concrete hasher type built by `RandomState` and also a public utility for ad hoc hashing. The per-thread seed increment directly affects hash map iteration order and collision resistance behavior.

## Risks

Caching keys is a performance optimization but must preserve per-map iteration variation; removing the increment could reintroduce deterministic iteration-order exposure. The random keys must remain private in `Debug`. The public contract says the algorithm and hash output are not stable, so tests must not pin exact `finish()` values except for explicitly fixed-key behavior. `DefaultHasher::new()` is deterministic by design and should not be confused with `RandomState`-seeded construction.

## Test/Build Signals

Signals include collection tests using `RandomState::default()` and `BuildHasher`, rustdoc examples for `HashMap::with_hasher`, debug output that does not reveal keys, and platform tests for `hashmap_random_keys()`. Security-sensitive review should check that multiple `RandomState::new()` calls on one thread do not reuse identical `(k0, k1)` pairs.
