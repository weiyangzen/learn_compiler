# Research: sources/rust/src/bootstrap/src/utils/cache.rs

## Purpose
`cache.rs` provides two caching facilities for bootstrap: a global string interner for compact, stable value reuse, and a write-once typed step-output cache for build graph execution.

## Important APIs and Data Structures
`Interned<T>` is a lightweight index into a per-type intern table. It implements copy/clone, equality by index, ordering/hash by dereferencing through the intern cache, string display/debug conveniences, and unsafe `Send`/`Sync`.

`TyIntern<T>` stores unique values in `items` and maps values to `Interned<T>` in `set`. `Internable` is the internal trait that provides a static cache and default `intern` method. `Interner` currently exposes `intern_str` for `String` values through the global `INTERNER`.

`Cache` stores a `RefCell<HashMap<TypeId, Box<dyn Any>>>`, where each `TypeId` maps to a `HashMap<S, S::Output>` for a bootstrap `Step`. Test builds also collect `ExecutedStep` metadata in execution order.

## Control Flow
Interning first checks the per-type map for an existing value. If present it returns the existing index; otherwise it clones or owns the value, appends it to the item vector, and records the index. Deref and hashing lock the global cache, fetch the referenced value, and extend the reference lifetime with `mem::transmute` because interned values are never evicted.

`Cache::put` looks up the step-type bucket by `TypeId`, downcasts it to the concrete `HashMap<S, S::Output>`, asserts the step was not already processed, records test metadata, then inserts the output. `Cache::get` creates the bucket if missing and returns a cloned output if present.

## Dependencies
This module depends on `crate::core::builder::Step` and test-only `StepMetadata`. It uses standard `Any`, `TypeId`, `RefCell`, `HashMap`, `LazyLock`, `Mutex`, and marker/formatting traits.

## Integration Points
The builder uses `Cache` to avoid executing the same typed step more than once and to retrieve prior outputs. The interner is used for common internable values, currently strings, and can be extended by implementing `Internable` for additional types.

## Risks
`Interned<T>` deref uses unsafe lifetime extension and relies on interned values never being removed. The global interner holds a mutex during deref/hash/order operations. `Cache` is not thread-safe because it uses `RefCell`, and duplicate `put` calls panic. `get` mutates the cache by creating empty buckets, which is harmless but can surprise callers inspecting type presence.

## Test and Build Signals
The companion tests cover duplicate string interning, equality against `&str`, borrowed versus owned interning, and low-level retrieval. Test-only `inspect_all_steps_of_type`, `contains`, and `into_executed_steps` support builder tests that inspect cache behavior.
