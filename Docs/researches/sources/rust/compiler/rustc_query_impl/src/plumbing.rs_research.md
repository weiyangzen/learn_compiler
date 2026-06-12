# Research: sources/rust/compiler/rustc_query_impl/src/plumbing.rs

## Purpose

`plumbing.rs` provides support functions around query execution: query job IDs and TLS context, recursion-depth overflow diagnostics, incremental query-value encoding, query key hash verification, disk-cache promotion, and disk-cache loading helpers.

## Important APIs and Data Structures

- `next_job_id()` allocates monotonically increasing nonzero query job IDs.
- `current_query_job()` reads the current query from TLS.
- `start_query()` enters a new `ImplicitCtxt` with updated query ID and depth.
- `encode_query_values()` serializes all cache-on-disk query values.
- `verify_query_key_hashes()` detects distinct keys that map to the same dep node.
- `promote_from_disk_inner()` loads a green disk-cached query value into memory.
- `loadable_from_disk()` and `try_load_from_disk()` wrap the optional on-disk cache.

## Control Flow

`start_query()` checks the recursion limit when requested, emits `QueryOverflow` through `depth_limit_error()`, and then runs the provider in a TLS context that records the active query. Encoding iterates only `CACHE_ON_DISK` query vtables, asserts no jobs are active, and writes eligible cache entries. Verification iterates all query caches and constructs dep nodes from keys to catch hash collisions. Promotion recovers a key from a green dep node and executes the query in get mode if a disk value must be materialized.

## Dependencies

The file depends on TLS `ImplicitCtxt`, `QueryVTable`, `QueryCache`, dep nodes and serialized indexes, cache encoder/decoder traits, query erase helpers, `for_each_query_vtable!`, active-job collection from `execution`, cycle-depth lookup from `job`, and diagnostics from the local `error` module.

## Integration Points

`execution.rs` calls `next_job_id()`, `current_query_job()`, `start_query()`, and disk-cache probes. `lib.rs` registers `encode_query_values()` and `verify_query_key_hashes()` as compiler hooks. Dep-kind vtables call `promote_from_disk_inner()` for query-backed nodes. On-disk cache implementations call into these helpers through query vtable closures generated in `query_impl.rs`.

## Risks

Depth accounting must match query modifiers; overcounting or undercounting changes recursion-limit behavior. Encoding assumes all query states are inactive. Hash verification is debug/verification gated but catches serious incremental correctness bugs. Disk promotion relies on key recovery and disk eligibility matching the generated vtable's cache-on-disk policy.

## Test and Build Signals

Signals include recursion-limit UI tests, incremental cache save/load tests, `-Zincremental-verify-ich`, debug assertion runs that verify dep-node uniqueness, and successful promotion of green disk-cached query values without creating dep nodes during deserialization.
